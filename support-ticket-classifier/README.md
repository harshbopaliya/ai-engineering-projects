# Support Ticket Classifier

A FastAPI service that reads a customer support ticket and returns its issue category, the team that should handle it, its priority, the customer's sentiment, and a confidence score. The classification is made by an OpenAI model inside a LangGraph pipeline that also redacts personal data, screens for prompt injection, validates the output, retries with a fallback prompt, and logs token cost.

This is a learning project. It shows the production concerns (validation, guardrails, versioned prompts, cost tracking) in small, separate modules. It is not a production system.

For a full walkthrough of the design, see [documentation.md](documentation.md).

## Overview

Teams that receive many support tickets need each one routed to the right queue quickly. Doing this by hand is slow, and a plain prompt to an LLM has known weaknesses: it can return invalid JSON, it can be steered by text inside the ticket, and it can expose personal data. This project puts a pipeline around the LLM call to deal with each of these concerns, and keeps each concern in its own module.

## Features

- Classifies a ticket into one of seven issue categories and one of five teams, with a priority, a customer sentiment, a confidence score and a one-line reasoning.
- Redacts email addresses, phone numbers and credit card numbers with regular expressions before the ticket reaches the classifier.
- Screens each ticket with a separate guard LLM call (LLM-as-a-judge). If the guard flags the ticket, or fails, the ticket is blocked and a safe classification is returned.
- Validates the classifier output with Pydantic and a business rule (low confidence must set `requires_human_review`).
- Retries with a shorter, more conservative prompt when validation fails, and returns a safe default if every retry fails.
- Keeps versioned system prompts in a registry (`v1`, `v2`) and selects one with the `PROMPT_VERSION` environment variable.
- Counts tokens with tiktoken and calculates an estimated cost per request from a price table.
- Uses `temperature=0` and `seed=42` for every classifier call, so the same ticket is intended to produce the same result.
- Serves a REST API (`/health`, `/prompts`, `/classify`) and includes a single-file browser demo UI.

## How it works

Each request runs through a LangGraph `StateGraph`. Every node reads the shared state, calls one production module, and writes its result back to the state.

```mermaid
flowchart LR
  A[pii_redact] --> B[injection_check]
  B --> C[classify]
  C --> D[validate]
  D -- pass or injection blocked --> E[cost_log]
  D -- fail --> F[fallback]
  F --> E
```

| Node | Module it calls | What it does |
|---|---|---|
| `pii_redact` | `production_modules/pii_redaction.py` | Replaces emails, phone numbers and card numbers with labels. |
| `injection_check` | `production_modules/prompt_injection.py` | Asks a guard LLM whether the raw ticket is an attack. Fails closed. |
| `classify` | `production_modules/structured_output.py` | Calls the classifier with the active prompt and the JSON schema. Skipped if blocked. |
| `validate` | `production_modules/validate_response.py` | Checks the result against the schema and business rules. Skipped if blocked. |
| `fallback` | `production_modules/fallback_retry.py` | Retries up to three times with a simpler prompt, then returns a safe default. |
| `cost_log` | `production_modules/cost_calculator.py` | Counts tokens and calculates cost. Always runs last. |

## Tech stack

- Python 3.11+
- FastAPI and Uvicorn for the HTTP API
- LangGraph for the pipeline
- LangChain with `langchain-openai` (`ChatOpenAI`) for model calls
- OpenAI models (default `gpt-4o-mini`)
- Pydantic v2 for schemas and validation
- tiktoken for token counting
- tenacity for retry with exponential backoff
- python-dotenv for configuration
- pytest for tests

## Project structure

```
support-ticket-classifier/
├── main.py                          # FastAPI app: /health, /prompts, /classify
├── graph.py                         # LangGraph pipeline (nodes and routing only)
├── schema.py                        # Enums and Pydantic models (TicketClassification, TicketState)
├── production_modules/
│   ├── structured_output.py         # The only place that makes classification LLM calls
│   ├── validate_response.py         # Schema and business-rule validation
│   ├── non_determinism.py           # temperature and seed helpers, plus a consistency check
│   ├── pii_redaction.py             # Regex-based PII detection and redaction
│   ├── prompt_injection.py          # LLM-as-a-judge injection guard
│   ├── prompt_versioning.py         # Versioned prompt registry (v1, v2)
│   ├── cost_calculator.py           # Token counting and cost tracking
│   └── fallback_retry.py            # Retry logic and the safe fallback classification
├── demo_ui/
│   └── index.html                   # Single-file browser demo
├── tests/
│   └── test_classifier.py           # pytest test suite
├── .env.example                     # Environment variable template
├── requirements.txt
└── documentation.md                 # Full design walkthrough
```

Each file under `production_modules/` has its own `if __name__ == "__main__"` demo block.

## Getting started

### Prerequisites

- Python 3.11 or newer
- An OpenAI API key

### Install

Run these commands from the `support-ticket-classifier` folder.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Configure

```bash
cp .env.example .env
```

Open `.env` and set `OPENAI_API_KEY`. The other values have defaults (see [Configuration](#configuration)).

### Run the API

```bash
python3 -m uvicorn main:app --reload --port 8000
```

On startup the server prints a banner with the model, prompt version, and whether PII redaction and cost tracking are enabled. The API is then available at `http://localhost:8000`, with interactive docs at `http://localhost:8000/docs`.

Call it with curl:

```bash
curl -X POST http://localhost:8000/classify \
  -H "Content-Type: application/json" \
  -d '{"ticket_text": "I was charged twice for order #9981!", "channel": "web_form"}'
```

### Run the demo UI

Open `demo_ui/index.html` in a browser. It calls `http://localhost:8000/classify`, so the API must be running. Use one of the three sample buttons, then click **Classify Ticket**.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Returns `{"status": "ok"}` without calling the LLM. |
| `GET` | `/prompts` | Lists the registered prompt versions and the active one. |
| `POST` | `/classify` | Classifies one ticket. |

`POST /classify` takes:

| Field | Type | Required | Constraints |
|---|---|---|---|
| `ticket_text` | string | Yes | 5 to 4000 characters |
| `channel` | string | No | `web_form` or `email` (default `web_form`) |

The response contains `issue_category`, `assigned_team`, `priority`, `user_sentiment`, `confidence_score`, `reasoning`, `requires_human_review`, `pii_detected`, `prompt_version`, `injection_blocked`, and `cost_info` (model, input and output tokens, and `total_cost_usd`).

| Status | Cause |
|---|---|
| `422` | The body fails validation, or the pipeline returned no classification. |
| `500` | An unexpected error inside the pipeline. |

Allowed values:

- `issue_category`: `order_issue`, `payment_issue`, `delivery_issue`, `product_issue`, `account_issue`, `refund_request`, `other`
- `assigned_team`: `fulfillment_team`, `payments_team`, `logistics_team`, `customer_support`, `tech_team`
- `priority`: `low`, `medium`, `high`, `critical`
- `user_sentiment`: `positive`, `neutral`, `negative`, `angry`

## Configuration

Set these in `.env`.

| Variable | Default | Description |
|---|---|---|
| `OPENAI_API_KEY` | (required) | Your OpenAI API key. |
| `PROMPT_VERSION` | `v2` | Which registered prompt to use (`v1` or `v2`). |
| `DEFAULT_MODEL` | `gpt-4o-mini` | Model for the classifier and the injection guard. |
| `LOG_COSTS` | `true` | If `true`, logs token counts and cost for each request. |

## Testing

```bash
pytest tests/test_classifier.py -v
```

The file defines eight tests. `test_valid_classification_passes`, `test_invalid_confidence_score_fails` and `test_injection_safe_ticket` are each defined twice in the file, and pytest runs the later definition.

The injection tests mock the guard, so they run without an API key. Some other tests call the full pipeline with `run_pipeline`, which makes real calls to OpenAI through the guard and the classifier unless they are mocked. Run those with a valid key.

Each module can also be run directly. The PII redaction, prompt versioning, cost calculator and response validation demos need no API key. The injection, structured output, non-determinism and fallback demos call OpenAI.

## Limitations

- The PII redaction is regex-based. It does not detect names or addresses, and the Luhn check on card numbers is turned off, so it can also match long digit strings that are not card numbers.
- The injection guard is another LLM call, so each request costs more and depends on the guard model's judgement. If the guard errors, the ticket is blocked.
- The cost calculator uses a hard-coded price table, which is labelled as the 2024 price. Check it against current prices before relying on the numbers.
- Prompts live in code, not in a database, and the registry has no A/B testing or rollback.
- There is no authentication, and CORS allows all origins.
- The validation rule set is small (one business rule, plus the schema checks).
- The pipeline prints the redaction result and the classifier output to the console.
