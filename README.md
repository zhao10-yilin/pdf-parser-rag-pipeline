# PDF Parser RAG Pipeline

Production-grade PDF parsing and RAG knowledge base system — from unstructured PDFs to interactive multi-turn Q&A.

## Architecture

```
PDF Input → MinerU Parser → 4-Layer Cleaning → Semantic Chunking → Dual Index
                                                                       ↓
                                                            ChromaDB + SQLite FTS5
                                                                       ↓
User Query → Self-RAG Decision → HyDE Rewriting → Hybrid Retrieval (RRF) → Rerank → Answer
```

## Features

### PDF Parsing & Cleaning
- **Strategy Pattern**: pluggable parser backends (MinerU by default)
- **4-layer composable cleaning**: regex denoising → n-gram repetition filter → OCR correction → paragraph repair
- **3-layer OOM protection**: daemon watchdog (RSS+GPU) → auto pool rebuild → global memory gate
- **Transactional checkpoint**: SQLite WAL 2-phase commit with SHA-256 hash tracking

### RAG Pipeline
- **Semantic chunking**: Markdown heading hierarchy + embedding boundary detection + small-to-big dual granularity
- **Hybrid retrieval**: Dense (ChromaDB) + Sparse (SQLite FTS5 BM25) with RRF fusion
- **Cross-encoder reranking**: BAAI/bge-reranker-large for precision
- **Self-RAG**: LLM decides whether retrieval is needed before executing
- **HyDE**: Hypothetical Document Embeddings bridge the vocabulary gap
- **Multi-turn chat**: session management with TTL expiry, anaphora resolution via LLM

### Evaluation
- Human annotation CLI (`annotate` → `evaluate` → `compare` → `significance`)
- NDCG@k, MRR, Recall@k, Precision@k
- Hold-out split (file_id stratified) + k-fold CV + paired t-test

### Deployment
- **CLI**: batch processing with configurable workers
- **FastAPI**: async HTTP API (`/parse`, `/rag/index`, `/rag/query`, `/rag/chat`)
- **Celery + Redis**: distributed async task queue

## Quick Start

```bash
# 1. Install dependencies
pip install chromadb sentence-transformers fastapi uvicorn celery redis scipy

# 2. Start the API
uvicorn pdf_parser.api:app --host 0.0.0.0 --port 8000

# 3. Open interactive docs
# http://localhost:8000/docs

# 4. Index a PDF
curl -X POST "http://localhost:8000/rag/index" \
     -H "Content-Type: application/json" \
     -d '{"file_path": "/path/to/document.pdf"}'

# 5. Ask a question
curl -X POST "http://localhost:8000/rag/query" \
     -H "Content-Type: application/json" \
     -d '{"query": "What are the elements of breach of contract?"}'

# 6. Multi-turn chat
curl -X POST "http://localhost:8000/rag/chat" \
     -H "Content-Type: application/json" \
     -d '{"message": "Tell me about Article 107"}'
```

## Project Structure

```
pdf_parser/
├── api.py                  # FastAPI async service
├── tasks.py                # Celery async tasks
├── celeryconfig.py         # Celery configuration
├── main.py                 # CLI batch entry point
├── base.py                 # Abstract BasePDFParser
├── strategies.py           # MinerU parser implementation
├── models.py               # Pydantic v2 frozen models
├── cleaning.py             # 4-layer text cleaning pipeline
├── orchestrator.py         # Batch orchestrator + OOM protection
├── sink.py                 # JSONL output + dead-letter log
├── checkpoint.py           # Simple file-based checkpoint
├── checkpoint_sqlite.py    # Transactional SQLite checkpoint
├── hooks.py                # Post-processing hooks
├── exceptions.py           # Custom exception types
├── logging_config.py       # Structured JSON logging
└── rag/                    # RAG subsystem
    ├── models.py           # DocumentChunk, QueryPlan, RAGResponse, etc.
    ├── chunker.py          # Semantic chunking (heading + embedding)
    ├── embedder.py         # Embedding service with LRU cache
    ├── vector_store.py     # ChromaDB + SQLite FTS5 stores
    ├── retriever.py        # Hybrid retrieval + reranker
    ├── llm_gateway.py      # Unified LLM client (DeepSeek/OpenAI/Qwen)
    ├── query_engine.py     # End-to-end query orchestration
    ├── indexer.py          # ParseResult → vector store pipeline
    ├── bridge.py           # Checkpoint ↔ RAG indexer state bridge
    ├── session.py          # Multi-turn conversation sessions
    ├── evaluation.py       # NDCG/MRR/Recall + split/CV + t-test
    ├── eval_cli.py         # CLI: annotate, evaluate, compare, significance
    ├── api.py              # RAG API routes (/rag/*)
    └── tasks.py            # Celery async indexing tasks
```

## Tests

```bash
pytest test_rag.py test_rag_eval.py test_rag_eval_reliability.py test_rag_chat.py test_rag_bridge.py -v
# 116 tests
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DEEPSEEK_API_KEY` | — | API key for query rewriting + answer generation |
| `PDF_PARSER_WORKERS` | CPU count | Number of parallel parsing workers |
| `PDF_PARSER_MAX_MEMORY_MB` | 4096 | Per-worker memory limit |
| `PDF_PARSER_OUTPUT_DIR` | `./output` | Extracted images output directory |

## Tech Stack

Python 3.13, FastAPI, Celery, Redis, ChromaDB, SQLite FTS5, Sentence-Transformers, Pydantic v2, psutil, Tenacity, scipy, pytest
