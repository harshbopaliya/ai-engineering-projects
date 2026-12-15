# Multi-Agent Customer Support (POC) — Async Human-in-the-Loop Refunds

A teaching-oriented, POC-level multi-turn support bot. It gathers information over several turns, compacts the conversation into a small structured ticket, routes it to a Billing or Refunds specialist, and sends **every** refund request to an asynchronous human-review queue. The customer is never blocked waiting for a human to review anything.

This is a learning project. It is not a production system, and it does not move any money.

## Overview

A support conversation often needs several turns before the bot knows enough to act. Each later step, such as routing, tool calls and approvals, only needs a few facts from that conversation, not the full transcript. This project shows how to ask for missing information, reduce the conversation to a structured record, route it to a specialist, and handle an approval that a human resolves later in a separate process.

## Features

- **Multi-turn information gathering**: the bot asks one clarifying question at a time until it has enough to act.
- **Context compaction**: the conversation is converted into a `CompactedTicketInfo` record (summary, category, order ID, refund amount, sentiment, completeness).
- **Routing**: billing issues go to the Billing Agent, refund requests go to the Refunds Agent, and other categories get a general support reply.
- **Database-backed tools**: the agents look up invoices, payment status and refund eligibility in an embedded SQLite database through a read-only connection.
- **Asynchronous approval**: eligible refunds are filed as `PendingApproval` records. An approver approves or denies them in the Approver Queue view, which runs a separate graph.
- **Resumable sessions**: a session ID can be re-entered to continue a conversation, and approval outcomes appear in the chat when it is reopened.

## How It Works

Each customer message runs one `StateGraph` invocation from start to finish. The graph never pauses to wait for an approver.

```mermaid
flowchart LR
  IG[info_gathering] -->|incomplete: ask one question| END1([END])
  IG -->|complete| CP[compaction]
  CP --> RT[route]
  RT -->|billing_issue| BA[billing_agent]
  RT -->|refund_request| RA[refunds_agent]
  RT -->|other categories| GS[general_support]
  RA -->|eligible: file PendingApproval| SS[(session_store)]
  SS -.->|Approver Queue view| AG[approval_graph]
  AG -->|approved or denied: message added to chat| SS
```

The approval graph (`pipeline/approval_graph.py`) is a second, independent graph invocation. It reads the pending approval from storage and adds the outcome message to the customer's chat history.

## Tech Stack

- Python 3.11+
- LangGraph (`StateGraph`) for the customer-turn graph and the approval graph
- LiteLLM for model calls (default model `gpt-4o-mini`, OpenAI)
- Pydantic v2 for the structured records
- SQLite (standard library `sqlite3`) for the mock order data
- Streamlit for the two views
- python-dotenv for configuration

## Project Structure

```
multi-agent-customer-support/
├── streamlit_app.py          # Entry point: sidebar switch between the two views
├── config.py                 # LLM model, database path and approval turnaround settings
├── pipeline/
│   ├── state.py              # SessionState, CompactedTicketInfo, PendingApproval and enums
│   ├── info_gathering.py     # LLM node: is there enough information? asks one question if not
│   ├── compaction.py         # LLM node: converts the conversation into CompactedTicketInfo
│   ├── graph.py              # Customer-turn graph: routing and the agent nodes
│   └── approval_graph.py     # Separate graph that resolves an approval
├── agents/
│   ├── billing_agent.py      # Looks up the invoice and payment status (no LLM call)
│   └── refunds_agent.py      # Checks eligibility; files a PendingApproval if eligible (no LLM call)
├── tools/
│   └── mock_tools.py         # lookup_invoice, check_payment_status, check_refund_eligibility
├── db/
│   ├── schema.sql            # Table definitions
│   ├── seed_data.sql         # 12 sample orders (ORD-1001 to ORD-1012)
│   ├── connection.py         # Read-only and admin SQLite connections
│   └── init_db.py            # Builds data/support.db from schema and seed data
├── session/
│   └── session_store.py      # In-memory sessions and pending approvals
├── llm/
│   └── client.py             # The only wrapper around litellm.completion()
├── views/
│   ├── customer_chat.py      # Customer Chat view
│   └── approver_queue.py     # Approver Queue view
├── conversation.md           # Example conversations to replay
├── documentation.md          # Design notes and data flow
├── data/support.db           # SQLite database (built by db/init_db.py)
├── requirements.txt
└── .env.example
```

## Getting Started

### Prerequisites

- Python 3.11+
- An OpenAI API key (or any provider and model that LiteLLM supports; see `LLM_MODEL` below)

### 1. Set up

Run these commands from the `multi-agent-customer-support` folder.

```bash
python3 -m venv .venv

#Mac Users run this command
source .venv/bin/activate

# Windows users run this command
.venv\Scripts\activate

pip install -r requirements.txt

# Create your .env file then edit the file to set your OPENAI_API_KEY value
cp .env.example .env
```

### 2. Build the database

The mocked tools read from an embedded SQLite database seeded with a
sample dataset. Build it once before first run:

```bash
python -m db.init_db
```

This creates `data/support.db` from `db/schema.sql` (table definitions) and
`db/seed_data.sql` (12 sample orders, `ORD-1001`..`ORD-1012`, covering a mix
of payment statuses and refund eligibility — see `db/seed_data.sql` for the
exact values). Re-running the command is safe any time you want to reset
to a known-clean dataset — it drops and recreates every table.

If you skip this step, the app bootstraps the database automatically the
first time a tool needs it (`db/connection.py::ensure_initialized`) — but
running it explicitly is the documented, primary path.

### 3. Run the app

```bash
streamlit run streamlit_app.py
```

Open the URL Streamlit prints (typically http://localhost:8501). Use the
sidebar to switch between **Customer Chat** and **Approver Queue**.

Check the file named `conversation.md` to find example conversations.

## Configuration

Everything configurable lives in `config.py` and is overridable via `.env`:

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | — | Required; read by LiteLLM, not by our code directly |
| `LLM_MODEL` | `gpt-4o-mini` | Any LiteLLM-supported model string |
| `DB_PATH` | `data/support.db` | Location of the embedded SQLite database |
| `APPROVAL_TURNAROUND_HOURS` | `24` | Cosmetic — used in the "under review" message |

## Where each concept lives

| Concept                          | File(s) |
|-----------------------------------|---------|
| Session (resumable across time)   | `session/session_store.py`, `pipeline/state.py::new_session_state` |
| Conversational memory/history      | `SessionState.conversation_history`, appended to in every node |
| Context compaction                 | `pipeline/compaction.py` |
| Tool usage (DB-backed mocks)        | `tools/mock_tools.py`, `db/` |
| Async human-in-the-loop            | `agents/refunds_agent.py` (files the request) + `pipeline/approval_graph.py` (resolves it) |
| Customer-turn orchestration        | `pipeline/graph.py` |

## Demo script

1. Open **Customer Chat**, send something vague ("I have a problem with my order") — the bot asks a clarifying question.
2. Give an order ID (e.g. `ORD-1003`) and describe the issue — after enough detail, the compacted JSON panel populates.
3. A billing-shaped issue routes to the Billing Agent, which looks up the order in the database and returns invoice/payment-status details in one turn.
4. A refund request (any amount, e.g. `ORD-1006`) routes to the Refunds Agent, which checks DB-backed eligibility and — if eligible — always files a `PendingApproval` and replies that it's under review. The graph run still completes normally; nothing blocks.
5. Try an ineligible order (`ORD-1005` or `ORD-1011`, both seeded as final-sale/past-window) — the bot explains why no refund is possible, no approval is filed.
6. Switch to **Approver Queue**, see the pending request, and Approve or Deny it. This runs a brand-new, independent graph invocation.
7. Go back to **Customer Chat**, re-enter the same session ID — the resolution message is already there, as if it arrived while you were away.
8. **New Session** starts a completely clean session with no leakage from the previous one.

## Deliberate scope decisions

- **No MCP.** Tools here are plain local Python functions
  (`tools/mock_tools.py`) called directly by the specialist agents. MCP
  exists to expose tools to *external* MCP clients — nothing in this POC
  needs that, so adding an MCP server would be indirection with no payoff.
  This is a deliberate decision, not an oversight.
- **Embedded SQLite, read-only tool access.** The mocked tools
  (`lookup_invoice`, `check_payment_status`, `check_refund_eligibility`)
  query a real embedded database (`db/`) instead of fabricating data.
  Every tool opens the database through
  `db.connection.get_read_only_connection()`, which uses SQLite's URI
  `mode=ro` — any `INSERT`/`UPDATE`/`DELETE` attempted through that
  connection fails with `sqlite3.OperationalError`, a real, DB-enforced
  guarantee. Worth being honest about a limitation: SQLite has no
  user/role system, so unlike Postgres there's no per-table `GRANT` to
  lean on. A read-only *connection* is the strongest access control an
  embedded, single-file database offers, and it's enough for this POC —
  only `db/init_db.py` (via `get_admin_connection`) ever opens a
  read-write connection, and nothing at runtime imports it.
- **No refund is ever issued by an agent.** Every eligible refund request,
  regardless of amount, is filed as a `PendingApproval` and goes to manual
  review (`agents/refunds_agent.py`). There is no `issue_refund` tool —
  issuing a refund is purely the outcome of a human clicking Approve in
  the Approver View (`pipeline/approval_graph.py`), never something the
  conversational agent does on its own.
- **No other persistent database.** Session and approval *state*
  (conversation history, compacted tickets, pending approvals) still live
  in module-level dicts (`session/session_store.py`) — only the mocked
  tools' reference data moved into SQLite. Every other module talks to
  session storage only through that file's functions, so swapping in a
  real database later is a one-file change.
- **Async, not blocking, approval.** A naive design would pause the graph
  mid-execution waiting for a human to click Approve/Deny. That's wrong
  here: the approver is a different person, working on their own schedule,
  and the customer should never be stuck staring at a spinner. Instead,
  "pending approval" is just a status value in a `PendingApproval` record —
  the customer-turn graph always runs start-to-finish and returns
  immediately, and the approval is resolved later by a *second*,
  independent graph invocation (`pipeline/approval_graph.py`) triggered from
  the Approver View. The two flows only ever meet through shared storage.
- **No LangGraph `interrupt()`.** Same reasoning as above — pause/resume
  would model the approval as a suspended execution, which contradicts the
  "never block the customer" requirement. Every `invoke()` call in this
  codebase runs to completion.
- **No production hardening.** No PII redaction, no prompt-injection
  detection, no retries/fallback models, no auth. Explicitly out of scope
  for a teaching POC.

## Limitations

- **Sessions and approvals are in memory.** They live in module-level dictionaries, so they are lost when the Streamlit server restarts. Only the mock order data survives, because it is in SQLite.
- **Approving does not move money.** The approve step adds a message with a generated confirmation ID to the chat. Nothing calls a payment system.
- **No authentication.** Anyone who can open the app can use both views, including the Approver Queue.
- **LLM output is parsed without recovery.** The info-gathering and compaction nodes call `json.loads` on the model reply, with no retry or schema check. A malformed reply raises an error.
- **No test suite** is included in the repository.

## Example conversations

`conversation.md` contains walkthroughs of each path: multi-turn gathering, both specialist agents, an ineligible refund, both approver outcomes, the general fallback, and session isolation. Run `python -m db.init_db` first, then replay them in the Customer Chat view.
