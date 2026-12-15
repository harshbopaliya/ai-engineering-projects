# AI Engineering Projects

End-to-end AI engineering projects: classification, RAG, agents with tools, multi-agent workflows and conversation memory.

These are projects I worked through while learning, one folder per project. Each folder has its own
code, `requirements.txt` and documentation.

| project | what it covers |
|---|---|
| [Support Ticket Classifier](support-ticket-classifier/) | Classifies support tickets with an LLM and structured output, with versioned prompts, cost logging and a demo UI. |
| [RAG Hybrid Search](rag-hybrid-search/) | A modular RAG pipeline with LangGraph and ChromaDB: chunking, hybrid search, generation and evaluation. |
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

API keys are never committed: each project that needs them has a `.env.example` listing the
variable names, and `.env` is in `.gitignore`.
