# AI Engineering Projects

Learning projects on LLM applications: classification, retrieval-augmented generation (RAG), agents with tools, multi-agent workflows and conversation memory.

Each project is a separate folder with its own code, `requirements.txt`, README and documentation. These are projects I worked through while learning. They are not production systems, and they are meant to be read, run and changed, not deployed.

| project | what it covers |
|---|---|
| [Support Ticket Classifier](support-ticket-classifier/) | Classifies support tickets with an LLM and structured output, with PII redaction, an injection guard, versioned prompts, cost logging and a demo UI. |
| [RAG Hybrid Search](rag-hybrid-search/) | A modular RAG pipeline with LangGraph and ChromaDB: chunking strategies, hybrid search (BM25 plus vectors) and answer generation with citations. |
| [Agentic AWS Resource Management](agentic-aws-resource-management/) | Manage AWS resources through natural language: Claude with tool use, a FastAPI backend and a Streamlit frontend. |
| [Multi-Agent Customer Support](multi-agent-customer-support/) | A multi-turn support bot with specialist agents, conversation compaction and asynchronous human approval for refunds. |
| [Agent Memory and Conversation History](agent-memory-conversation/) | An e-commerce support chatbot that stores conversations in Redis, with a sliding window plus summaries so chats survive restarts. |

## Running a project

```bash
cd <project-folder>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # if the project has one; add your own API keys
```

Each project's README lists its exact setup and run commands.

## API keys

Most projects call a hosted model, so you need your own key:

- OpenAI key: support-ticket-classifier, rag-hybrid-search, multi-agent-customer-support and agent-memory-conversation.
- Anthropic key and AWS credentials: agentic-aws-resource-management.

API keys are never committed: each project that needs them has a `.env.example` listing the
variable names, and `.env` is in `.gitignore`.
