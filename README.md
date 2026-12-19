<div align="center">

# AI Privacy Layer

**A stateless reverse proxy that de-identifies LLM traffic in flight.**<br/>
Regex and spaCy NER run in parallel to tokenize PII before a request reaches OpenAI or Anthropic, and the response is re-identified from an in-memory, conversation-scoped mapping before it reaches your app.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688?logo=fastapi&logoColor=white) ![spaCy](https://img.shields.io/badge/spaCy-en__core__web__sm-09a3d5) ![httpx](https://img.shields.io/badge/httpx-async-4b5563) ![OpenAI](https://img.shields.io/badge/OpenAI-supported-412991) ![Anthropic](https://img.shields.io/badge/Anthropic-supported-d97757) ![License](https://img.shields.io/badge/license-MIT-yellow)

<img src="docs/media/before-after.svg" width="100%" alt="Before and after: the app sends a message with a name, company, city, email, phone and card number; the model provider receives tokens like {{PERSON_1}} and {{EMAIL_1}}; the app gets the reply back with the real values restored"/>

</div>

## Overview

Prompts sent to a hosted LLM leave your trust boundary. This proxy sits on that boundary. It speaks the providers' own wire formats, so adopting it is a base-URL change, and it holds no state beyond the lifetime of a single request: no database, no cache, no Redis.

| | |
|---|---|
| **Detection** | Compiled regex (structured PII) ∥ spaCy NER (free-text entities), merged by span |
| **Transform** | Typed, deterministic placeholders: `{{EMAIL_1}}`, `{{PERSON_2}}` |
| **Scope** | One mapping per conversation, rebuilt from the message history on every request |
| **Providers** | OpenAI Chat Completions, Anthropic Messages |
| **Overhead** | ~5.9 ms median per request (M3 Pro, see [Performance](#performance)) |

## Architecture

<img src="docs/media/flow.svg" width="100%" alt="Request flow: your app sends real data; the proxy detects and tokenizes it; the LLM provider sees only tokens; the proxy restores the real values in the reply"/>

```
app/
├── main.py                      FastAPI app, logging, health
├── api/proxy.py                 routes, X-Target-API-Key handling, upstream error mapping
├── adapters/
│   ├── openai_adapter.py        anonymize messages[] → POST → restore choices[].message.content
│   └── anthropic_adapter.py     anonymize messages[] → POST → restore content[] text blocks
└── anonymization/
    ├── tokenizer.py             parallel detection, span merge, tokenize, restore
    ├── ner_detector.py          lazy-loaded spaCy singleton, label mapping
    └── pattern_loader.py        compiles patterns.json at startup
```

Each provider has its own adapter because the request and response shapes differ: OpenAI returns text under `choices[].message.content`, Anthropic as typed blocks under `content[]`, where only `type == "text"` blocks are restored. The anonymization core is provider-agnostic.

## How the anonymizer works

### 1. Parallel detection

Two detectors run concurrently on a `ThreadPoolExecutor(max_workers=2)`. Each returns `(value, type, start, end)` spans over the same string.

| Detector | Finds | How |
|---|---|---|
| Regex | `CREDIT_CARD`, `EMAIL`, `SSN`, `PHONE`, `IP_ADDRESS` | Patterns from [`patterns.json`](patterns.json), with formatted and unformatted variants (`123-45-6789` and `123456789`) |
| spaCy NER | `PERSON`, `ORG`, `LOCATION` | `en_core_web_sm`; the `GPE` and `LOC` labels both map to `LOCATION` |

spaCy is loaded lazily as a process-wide singleton, so the ~1–2 s model load is paid once. If spaCy or the model is missing, NER disables itself and the proxy keeps running on regex alone.

### 2. Span merge

The detectors can claim the same characters: NER may tag part of an email as an `ORG`. Overlaps are resolved in favour of precision. Every regex span is kept, and an NER span is added only if it intersects none of them:

```python
overlaps = not (ner_end <= regex_start or ner_start >= regex_end)
```

### 3. Right-to-left substitution

Swapping a value for a token changes the string's length and would invalidate every offset after it. Spans are sorted by start offset **descending** and substituted right to left, so each replacement only shifts text that has already been processed. No offset bookkeeping is needed.

### 4. Conversation-scoped tokens

Chat APIs are stateless: clients resend the whole history on every call. The proxy uses that instead of storing sessions. On each request it walks `messages[]` in order, carrying a `value → token` map:

```
turn 1  user: "Card 4532-1234-5678-9010"    → {{CREDIT_CARD_1}}
turn 3  user: "Refund 4532-1234-5678-9010"  → {{CREDIT_CARD_1}}   reused, not _2
```

The same value always gets the same token within a conversation, so the model can reason about identity ("the card from earlier") without seeing the value. Counters are per type and reset per request, which makes token assignment deterministic for a given history.

### 5. Re-identification

The response is rewritten with the inverse `token → value` map, and the mapping goes out of scope with the request. Provider keys arrive in `X-Target-API-Key`, are forwarded as `Authorization: Bearer` (OpenAI) or `x-api-key` (Anthropic), and are never stored.

## Getting started

### Prerequisites

- Python 3.11+
- An OpenAI or Anthropic API key

### Install

```bash
git clone https://github.com/spakcity/AI_privacy_layer.git && cd AI_privacy_layer
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### Configure

Create `.env` (every value is optional):

```bash
PORT=8000
ENVIRONMENT=development
LOG_LEVEL=INFO                 # DEBUG prints pre- and post-anonymization text; development only
OPENAI_API_KEY=sk-...          # read by the test scripts, not the proxy
ANTHROPIC_API_KEY=sk-ant-...
```

### Run

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
curl http://127.0.0.1:8000/health          # {"status":"healthy"}
```

### Send a request

<details open>
<summary><b>OpenAI</b></summary>

<br/>

```bash
curl http://127.0.0.1:8000/v1/proxy/openai/chat/completions \
  -H "X-Target-API-Key: $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "gpt-4o",
        "messages": [{"role": "user", "content": "Draft a reply to Sarah Chen at sarah.chen@acme.com"}]
      }'
```

With the official SDK, point `base_url` at the proxy and pass your key as a header:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8000/v1/proxy/openai",
    api_key="unused",
    default_headers={"X-Target-API-Key": os.environ["OPENAI_API_KEY"]},
)
```

</details>

<details>
<summary><b>Anthropic</b></summary>

<br/>

```bash
curl http://127.0.0.1:8000/v1/proxy/anthropic/messages \
  -H "X-Target-API-Key: $ANTHROPIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "claude-sonnet-4-20250514",
        "max_tokens": 512,
        "messages": [{"role": "user", "content": "Summarise the ticket from Sarah Chen, card 4532-1234-5678-9010"}]
      }'
```

</details>

### Endpoints

| Endpoint | Method | Upstream |
|---|---|---|
| `/v1/proxy/openai/chat/completions` | POST | `api.openai.com/v1/chat/completions` |
| `/v1/proxy/anthropic/messages` | POST | `api.anthropic.com/v1/messages` |
| `/health` | GET | none |

Upstream HTTP errors keep their original status code; connection failures return `503`.

## Extending detection

Add a pattern to `patterns.json` and restart. The `type` becomes the token prefix; no code change is needed.

```json
{
  "name": "iban",
  "type": "IBAN",
  "regex": "\\b[A-Z]{2}\\d{2}[A-Z0-9]{11,30}\\b",
  "description": "International bank account numbers"
}
```

To tokenize more NER labels (for example `NORP` or `FAC`), add them to `ENTITY_TYPE_MAP` in [`app/anonymization/ner_detector.py`](app/anonymization/ner_detector.py).

## Performance

200 iterations on a one-paragraph message containing six sensitive values, Apple M3 Pro, after warm-up:

| Stage | Median | p95 |
|---|---|---|
| Regex detection | 0.02 ms | 0.03 ms |
| spaCy NER | 5.67 ms | 6.18 ms |
| Full `anonymize()`: parallel detect, merge, substitute | 5.85 ms | 6.32 ms |

NER dominates. Because the detectors run concurrently, total time tracks NER rather than the sum of the two. Against an LLM round trip of one to several seconds, the proxy adds well under 1% of latency. The spaCy model uses ~50 MB of memory.

## Testing

The scripts in [`tests/`](tests/) run against a live proxy on port 8000 and read keys from `.env`.

```bash
./tests/test_proxy.sh                      # routing and validation, no keys needed
./tests/test_openai.sh                     # end to end through OpenAI
./tests/test_anthropic.sh                  # end to end through Anthropic
./tests/test_ner.sh                        # names, organisations, locations
./tests/test_conversation_consistency.sh   # same value → same token across turns
```

## Limitations and roadmap

- **Streaming.** SSE is not supported yet. A token can be split across chunks, so restoring needs a small look-ahead buffer.
- **Assistant turns.** Only `user` messages are scanned; a value the model echoes back in plain text is re-sent as-is on later turns.
- **Recall.** NER is bounded by `en_core_web_sm`; `en_core_web_trf` trades latency for recall.
- **Precision.** The unformatted 9- and 10-digit patterns can match order numbers.
- **Operations.** No rate limiting, proxy-side auth or audit log yet.

## License

[MIT](LICENSE)
