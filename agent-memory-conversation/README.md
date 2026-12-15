# Agent Conversation Memory Demo

An e-commerce support chatbot whose conversations are stored in Redis, so a chat continues even after you stop and start the service. The agent looks up orders and shipments with tools, and it only sends a window of recent messages plus a rolling summary to the LLM, so long chats stay bounded. For how it works and why, see [documentation.md](documentation.md).

This is a learning project. It is not a production system.

## Overview

A chat agent has no memory of its own. Each request must include whatever history the model needs, and that history must be stored somewhere that survives a restart. This project stores every message in Redis, sends only the recent messages plus a summary of older ones to the model, and runs the same memory logic from a web UI and from a terminal.

## Features

- **Persistent chats in Redis**: every user message, assistant reply and tool call is stored, so chats survive a restart.
- **Sliding window plus rolling summary**: the last `WINDOW_SIZE` messages are sent verbatim. Older messages are folded into a summary once enough of them have built up.
- **Chat titles**: the first message of a new chat is used to generate a short sidebar title.
- **Three order tools** backed by SQLite: list recent orders, get order details, and get shipment status.
- **Customer isolation**: the logged-in customer's ID is supplied by the server, never by the model, and every query checks ownership.
- **Two interfaces**: a browser chat page served by FastAPI, and a terminal chat (`python -m agent.cli`).
- **Redis inspection**: a demo script writes sample sessions you can read with `redis-cli`.

## How It Works

```mermaid
flowchart LR
  UI["ui/ chat page"] -->|REST| API["api/ routes"]
  CLI["agent/cli.py"] --> CS
  API --> CS["agent/chat_service.chat_turn"]
  CS --> RET["memory/conversation/retrieval"]
  CS --> AG["agent/support_agent.run_agent"]
  CS --> STO["memory/conversation/storage"]
  CS --> SUM["memory/conversation/summarizer"]
  AG --> LLM["llm/llm_client (LiteLLM)"]
  SUM --> LLM
  AG --> TOOLS["tools/order_tools"]
  TOOLS --> SQL[("SQLite: orders db")]
  STO --> R[("Redis")]
```

Each chat turn runs three steps:

1. **Retrieval**: `retrieval.build_context()` builds the context from the system message, the rolling summary (if there is one), and the recent messages.
2. **Agent**: `run_agent()` calls the model. If the model asks for a tool, the tool runs and its result is sent back. This repeats up to `MAX_TOOL_ROUNDS` (5) times.
3. **Storage**: the user message and the agent's new messages are saved to Redis. Then the chat title and the summary are updated if needed. A failure in these two steps is logged and does not lose the reply.

### Redis data model

| Key | Type | Contents |
|---|---|---|
| `session:{sid}:messages` | List | One JSON message per entry, appended with `RPUSH` |
| `session:{sid}:meta` | Hash | `user_id`, `title`, `summary`, `summarized_upto`, `created_at`, `updated_at`, `message_count` |
| `user:{uid}:sessions` | Sorted set | Session IDs scored by last update time (drives the sidebar order) |

## Tech Stack

- Python 3.10+
- FastAPI and Uvicorn for the API, and a static file mount for the UI
- LiteLLM for model calls, with `openai/gpt-4o-mini` as the default model
- Redis (`redis` Python client), run with Docker Compose
- SQLite (standard library) for the sample order data
- Pydantic for the request and response models
- python-dotenv for configuration
- `mcp` is listed in `requirements.txt`. The project does not use MCP, but the LiteLLM version used here imports it when tools are passed (see [Things to know](#things-to-know)).

## Project Structure

```
agent-memory-conversation/
├── main.py                       # FastAPI entry point (python main.py)
├── agent/
│   ├── chat_service.py           # chat_turn(): retrieval -> agent -> storage
│   ├── support_agent.py          # run_agent() tool loop and the system message
│   └── cli.py                    # Terminal chat
├── api/
│   ├── routes_chat.py            # POST /chat
│   ├── routes_sessions.py        # /users, /sessions, /sessions/{id}/messages
│   └── schemas.py                # Request and response models
├── memory/
│   ├── redis_client.py           # Shared Redis connection and ping
│   └── conversation/
│       ├── storage.py            # Redis reads and writes for messages and metadata
│       ├── history.py            # Message format, timestamps and UI filtering
│       ├── retrieval.py          # Window and summary: builds the LLM context
│       └── summarizer.py         # Rolling summary and chat titles
├── tools/
│   └── order_tools.py            # Three tools and their schemas
├── llm/
│   └── llm_client.py             # The only wrapper around LiteLLM
├── config/
│   ├── settings.py               # Environment settings
│   └── prompts.py                # System, summary and title prompts
├── db/
│   ├── database.py               # SQLite connection and table creation
│   └── seed.py                   # Sample customers, orders, items and shipments
├── scripts/
│   └── demo_storage.py           # Writes sample sessions to Redis
├── ui/                           # index.html, app.js, style.css (chat page)
├── docker-compose.yml            # Redis 7 with append-only file on
├── documentation.md              # Design notes, trade-offs and limitations
├── requirements.txt
└── .env.example
```

The packages `memory/episodic`, `memory/procedural` and `memory/semantic` are empty placeholders.

## Prerequisites

- Python 3.10 or newer
- Docker Desktop, installed and running (for Redis)
- An OpenAI API key

## Set up

Run every command from the project root folder.

**Step 1. Create a virtual environment and install dependencies**
*** For windows cmd prompt, the commands might differ, please check online***
```bash
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
```

**Step 2. Create your `.env` file**
```bash
cp .env.example .env
```
Open `.env` and set your key:
```
OPENAI_API_KEY=sk-...
```
Leave the other values as they are.

**Step 3. Start Redis**
```bash
docker compose up -d
```

**Step 4. Check that Redis is reachable**
```bash
python3 -m memory.redis_client
```
Expected output: `Redis OK at redis://localhost:6379/0`

**Step 5. Create the demo order data (optional)**

The server creates it automatically on first start. To create or reset it manually:
```bash
python3 -m db.seed
```

## Run

**Step 6. Start the server**
```bash
python3 main.py
```
Wait for the line `Uvicorn running on http://127.0.0.1:8000`. This can take around 20 seconds.

**Step 7. Open the chat UI**

Go to http://localhost:8000 in your browser.

The API docs are at http://localhost:8000/docs.

## Try it

1. Pick **Carol Lee** in the customer dropdown.
2. Ask: `Show me my last 3 orders`
3. Ask: `Why is my coffee maker order delayed?`
4. Ask: `When will it arrive now?`
5. Click **+ New chat** and ask about another order. Both chats appear in the left sidebar.
6. Stop the server (`Ctrl+C`), start it again with `python main.py`, and reload the page. Your chats are still there. Open one and ask `What was the reason for the delay again?`

Customers and the orders they own:

| Customer | Orders |
|---|---|
| Alice Johnson (C001) | ORD-1001, ORD-1002 |
| Bob Smith (C002) | ORD-1003, ORD-1004 |
| Carol Lee (C003) | ORD-1005 (delayed), ORD-1006 (cancelled) |

## Terminal chat (optional)

The same memory code runs from a terminal:

```bash
python -m agent.cli --user C001                  # start a new chat
python -m agent.cli --user C001 --list           # list this user's past chats
python -m agent.cli --user C001 --session <id>   # resume a past chat
```

## Look inside Redis

Write sample sessions to Redis with the demo script, then inspect them:

```bash
python -m scripts.demo_storage                   # leaves the data in Redis
python -m scripts.demo_storage --clean           # deletes the demo sessions of C001
```

```bash
docker exec -it agent-memory-redis redis-cli
```
Then, for example:
```
KEYS *
ZREVRANGE user:C003:sessions 0 -1
HGETALL session:<session_id>:meta
LRANGE session:<session_id>:messages 0 -1
```

## Stop and clean up
```bash
# stop the server: Ctrl+C
docker compose stop        # stop Redis, keep all chats
docker compose down        # remove the container, keep all chats
docker compose down -v     # remove the container AND delete all stored chats
```

## Configuration

Set these in `.env`. Inline `# comments` are allowed on `WINDOW_SIZE` and `SUMMARY_TRIGGER`.

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | (required) | Read by LiteLLM from the environment. |
| `LLM_MODEL` | `openai/gpt-4o-mini` | Any LiteLLM model string. |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL. |
| `SQLITE_PATH` | `db/orders.db` | SQLite file with the sample orders. |
| `WINDOW_SIZE` | `10` | Number of most recent messages sent to the model verbatim. |
| `SUMMARY_TRIGGER` | `10` | A new summary is written once this many messages have fallen outside the window. |

`MAX_TOOL_ROUNDS` (5) is set in `config/settings.py`. The LLM client uses a 30-second timeout and makes no retries.

## Things to know

- **The first LLM call can be slow.** On the development machine the first request to OpenAI took over 80 seconds, then later calls took about 1 second. The same delay occurs with the OpenAI SDK alone, so it is connection setup (DNS, IPv6, VPN or proxy), not this code. Send one message before presenting.
- **Server start takes about 20 seconds.** Importing LiteLLM is slow, especially on Python 3.14. Python 3.12 or 3.13 is quicker.
- **`mcp` is in `requirements.txt` on purpose.** This LiteLLM version imports it when tools are passed, even though this project uses no MCP.
- **Run commands from the project root,** and use `python -m package.module` for scripts. Running `python db/database.py` fails with `No module named 'config'`.
- **Redis must be running** before the server starts. `/health` shows whether it is reachable.
- **Console logs explain the memory behaviour:** `[llm] call #N`, `[tool] ...`, and `[memory] context = system + summary + N recent of M stored messages`.

## Limitations

- **No authentication.** Users pick a customer from a dropdown. A real system derives `user_id` from a verified login.
- **No expiry or deletion.** Redis keeps every message with no TTL, and there are no delete or rename endpoints in the API.
- **No concurrency control.** Two simultaneous messages in one session could interleave, and two summarizations could race.
- **Token budgeting.** The window is measured in messages, not tokens, and tool result size is not capped.
- **Summary quality.** A summary can lose or distort facts.
- **Privacy.** Messages include billing details. There is no encryption, PII redaction or access auditing.
- **Streaming.** Replies arrive all at once.
- **Observability.** Only `print` logging.
- **Housekeeping failures are only printed.** A failed title or summary does not fail the turn; the failure appears in the console output only.
