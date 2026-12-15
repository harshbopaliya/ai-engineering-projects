# RAG Documentation Assistant

A Retrieval-Augmented Generation (RAG) pipeline built with Python, LangGraph, and ChromaDB. It answers questions from a set of Markdown documents, cites the section each answer came from, and refuses to answer when the documents do not contain the answer. Each concept lives in its own module so you can read one piece at a time.

This is a learning project. It is not a production system.

---

## Overview

A language model on its own only knows what it was trained on, so it can invent answers about your documents. RAG fixes this by first retrieving the parts of the documents that match the question, then asking the model to answer only from those parts. The quality of the answer depends heavily on how the documents were split into chunks and how the chunks were searched. This project compares two chunking strategies and two search methods, so you can see how each choice changes the answers.

---

## What This Project Teaches

1. **Character vs Semantic Chunking** — Why splitting at fixed byte counts destroys code blocks and mixes topics, and how splitting at Markdown `##` headers preserves meaning boundaries.
2. **Hybrid Chunking** — How a word-count gate triggers `###` sub-splitting for oversized sections, combining the best of structural and size-aware chunking.
3. **Embedding & Vector Storage** — How `sentence-transformers` converts text into fixed-size vectors, and how ChromaDB's HNSW index stores and retrieves them from disk.
4. **Hybrid Search (BM25 + Vector + RRF)** — Why keyword search (BM25) finds exact function names that semantic search misses, and how Reciprocal Rank Fusion merges both ranked lists.
5. **LangGraph RAG Pipeline** — How a `StateGraph` wires three pure-function nodes (retrieve → build_prompt → generate) into a traceable, error-handled pipeline.

---

## What It Does

- Splits Markdown documents into chunks in two ways: fixed 500-character windows with 50-character overlap, or sections split at `##` headers (with `###` splitting for sections over 400 words).
- Embeds each chunk with the `all-MiniLM-L6-v2` sentence-transformers model and stores the vectors and metadata in a persistent ChromaDB collection.
- Answers a question by combining a BM25 keyword ranking and a vector similarity ranking with Reciprocal Rank Fusion, keeping the top 5 chunks.
- Builds a prompt that tells the model to answer only from the retrieved chunks and to cite them as `[Source: <doc>, Section: <section>]`.
- Calls `gpt-4o-mini` through the OpenAI API and extracts the citations from the answer with a regular expression.
- Prints a chunking comparison (average words per chunk, broken code blocks, broken tables) without needing an API key.

---

## How It Works

Querying runs a three-node LangGraph pipeline. If retrieval fails, the graph ends early with an error.

```mermaid
flowchart LR
  Q[Question] --> R["retrieve_node<br/>hybrid_search: BM25 + vector + RRF"]
  R -- error --> X([END with error])
  R --> P["build_prompt_node<br/>prompt_builder"]
  P --> G["generate_node<br/>answer_generator: gpt-4o-mini"]
  G --> A[Answer with citations]
```

Ingestion is a separate path: a demo script reads the `.md` files in `docs/`, splits them with one of the chunkers, embeds the chunks with `vectorstore/embedder.py`, and upserts them into ChromaDB with `vectorstore/store.py`.

---

## Tech Stack

- Python
- LangGraph (`StateGraph`) for the query pipeline
- ChromaDB (persistent client) for vector storage
- sentence-transformers, model `all-MiniLM-L6-v2`, for embeddings
- rank-bm25 (`BM25Okapi`) for keyword search
- OpenAI Python SDK, model `gpt-4o-mini`, for answer generation
- python-dotenv for loading `.env`

---

## Add Your Documents

Place `.md` files in `docs/`. Two documents are already included:

| File | Content |
|------|---------|
| `docs/MCP_Documentation.md` | Healthcare Patient Records MCP Server guide |
| `docs/DOCUMENTATION.md` | AI Agents — Traditional Function Tools vs MCP |

---

## Setup

Run these commands from the `rag-hybrid-search` folder.

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Copy the example env file and add your key
cp .env.example .env
# Edit .env and set OPENAI_API_KEY=sk-...
```

The first run downloads the embedding model from Hugging Face.

---

## Demo — Character vs Semantic Chunking

This is the core demo. Run the steps below in order to see exactly how chunking strategy affects RAG answer quality.

---

### Step 1 — Ingest with Character Splitting

Character splitting cuts at fixed 500-character intervals, ignoring section boundaries, code blocks, and tables.

```bash
python demo/ingest_char.py
```

Expected output: ~60–70 chunks created from the two documents.

---

### Step 2 — Query with Character-Split Chunks

```bash
python demo/user_query.py "Does this project use a remote Google Maps MCP server?"
```

**What to observe:**
- The BM25 and vector results printed before the answer will show fragmented chunks — content mid-sentence, broken code blocks, sections mixed together.
- The answer may be vague, miss key details, or reference the wrong context because the retrieved chunks don't align with meaningful document sections.

---

### Step 3 — Delete the Vector Store

```bash
rm -rf chroma_data/*
```

This clears all stored chunks and embeddings. The folder itself is preserved (it's in `.gitignore`). On Windows, delete the contents of `chroma_data/` in File Explorer or PowerShell instead.

---

### Step 4 — Ingest with Semantic (Structure-Based) Chunking

Semantic splitting cuts at `##` Markdown headers. Sections over 400 words are further split at `###` headers. Every chunk is a complete, self-contained section.

```bash
python demo/ingest_structure_based.py
```

Expected output: ~18–22 chunks — far fewer but each chunk is a whole section.

---

### Step 5 — Query with Semantic Chunks

```bash
python demo/user_query.py "What Python code do I need to connect an agent to the Maps MCP server?"
```

**What to observe:**
- The retrieved chunks will be complete sections — the MCPToolset setup code, the StreamableHTTPConnectionParams block — intact and in context.
- The answer will include the actual Python code snippet and a precise citation like `[Source: DOCUMENTATION.md, Section: Modern Approach: MCP_Maps_Agent]`.

---

### Optional — Chunking Stats Comparison

To see a side-by-side statistical comparison of both strategies (broken code blocks, broken tables, average words per chunk) without touching the database:

```bash
python demo/chunking_comparison.py
```

---

### Non-Hallucination Test

Ask a question that is not in any document. The system should refuse rather than invent an answer:

```bash
python demo/user_query.py "What is the rate limit on the Stripe API?"
```

Expected: `I could not find an answer to this question in the provided documentation.`

---

## Project Structure

```
rag-hybrid-search/
├── docs/
│   ├── MCP_Documentation.md       # Source document 1
│   └── DOCUMENTATION.md           # Source document 2
├── config/
│   └── settings.py                # All constants — chunk size, model name, paths, top-k
├── chunking/
│   ├── character_splitter.py      # Fixed-interval splitting (the "bad" baseline) and the Chunk type
│   ├── semantic_splitter.py       # Header-boundary splitting with hybrid H3 gate
│   └── comparison.py              # Runs both strategies and computes stats
├── vectorstore/
│   ├── embedder.py                # Loads SentenceTransformer, encodes chunks
│   └── store.py                   # ChromaDB PersistentClient — upsert and load
├── retrieval/
│   ├── semantic_search.py         # RetrievedChunk type, plus a vector-only search (not called by the pipeline)
│   └── hybrid_search.py           # BM25 + vector + Reciprocal Rank Fusion (used by the pipeline)
├── generation/
│   ├── prompt_builder.py          # Assembles system prompt + grounded user message
│   └── answer_generator.py        # Calls OpenAI API, extracts citations
├── pipeline/
│   ├── state.py                   # RAGState TypedDict shared across all nodes
│   ├── nodes.py                   # Three LangGraph nodes
│   └── graph.py                   # StateGraph wiring + run_query() entry point
├── demo/
│   ├── chunking_comparison.py     # Stats comparison, no API key needed
│   ├── ingest_char.py             # Ingest with character splitting (step 1 of demo)
│   ├── ingest_structure_based.py  # Ingest with semantic splitting (step 4 of demo)
│   └── user_query.py              # Ask the pipeline a question (steps 2 and 5)
├── main.py                        # Currently contains only a docstring with the demo sequence
├── requirements.md                # Build specification the project was written against
├── Project_Documentation.md       # Detailed write-up of concepts, flow and code
├── chroma_data/                   # Created by ChromaDB on first ingest — in .gitignore
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## Configuration

All constants live in `config/settings.py`.

| Setting | Value | Meaning |
|---|---|---|
| `DOCS_PATH` | `docs` | Folder scanned for `.md` files. |
| `CHROMA_PATH` | `chroma_data` | Where ChromaDB stores its files. |
| `COLLECTION_NAME` | `rag_docs` | ChromaDB collection name. |
| `EMBED_MODEL` | `all-MiniLM-L6-v2` | Sentence-transformers embedding model. |
| `CHAR_CHUNK_SIZE` / `CHAR_CHUNK_OVERLAP` | `500` / `50` | Character splitter window and overlap. |
| `SEMANTIC_MAX_WORDS` | `400` | Sections above this word count are split at `###`. |
| `TOP_K` | `5` | Chunks returned by retrieval and sent to the model. |

The model name for generation (`gpt-4o-mini`) and the RRF constant (`60`) are set inside `generation/answer_generator.py` and `retrieval/hybrid_search.py`.

---

## Troubleshooting

- **`Collection not found. Run demo/02_ingest.py first.`** This message comes from `vectorstore/store.py`. The file it names is now `demo/ingest_structure_based.py` (or `demo/ingest_char.py`). Run one of the ingest scripts first.
- **Changing `EMBED_MODEL`** requires deleting `chroma_data/` and ingesting again, because vectors from different models are not compatible.

---

## Limitations

- Hybrid search reads every chunk from ChromaDB and rebuilds the BM25 index on every query. This is fine for a small corpus, and slow for large ones.
- ChromaDB's HNSW index parameters are chosen automatically and cannot be tuned here.
- Citations are extracted with a regular expression. If the model formats a citation differently, the citation is missed.
- The non-hallucination behaviour depends on the prompt. It is not checked by any automated test.
- No evaluation is implemented. `Project_Documentation.md` describes RAGAS as a possible extension.
- `main.py` does not run anything. Use the demo scripts instead.

---

## Upgrading the Vector Store

ChromaDB's HNSW index parameters (`m`, `ef_construct`) are chosen automatically here — good for getting started, but not tunable. To configure them explicitly, swap `vectorstore/store.py` for a Qdrant client:

```python
# vectorstore/store.py (Qdrant version)
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, HnswConfigDiff, VectorParams

client = QdrantClient(url="http://localhost:6333")
client.create_collection(
    collection_name=COLLECTION_NAME,
    vectors_config=VectorParams(size=384, distance=Distance.COSINE),
    hnsw_config=HnswConfigDiff(m=16, ef_construct=100),
)
```

No other file needs to change — `nodes.py`, `graph.py`, and the demo scripts are all unaffected.
