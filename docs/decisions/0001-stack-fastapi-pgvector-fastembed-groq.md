# 0001 — Stack: FastAPI + PostgreSQL/pgvector + fastembed + Groq (OpenAI-compatible)

- **Status:** Accepted
- **Date:** 2026-12-15
- **Requirements:** FR-07, FR-08, FR-11, FR-14, FR-16, FR-18, NFR-01, NFR-08

## Context

ragdesk must be self-hostable, cost $0 to run (no credit card anywhere), fit in ~512 MB RAM on a free
host, and show retrieval engineering done properly: hybrid search, citations, evaluation and budget
control. It is a portfolio project, so the code should be small enough to read and should use mainstream
tools an interviewer recognises.

### Prior art checked
| Project | What it is | Why not just use it / how ragdesk differs |
|---|---|---|
| Onyx (ex-Danswer) | Full enterprise search/chat product, many connectors, UI | Heavy (many services); ragdesk is a small API you can read end to end. |
| AnythingLLM | Desktop/server app, workspaces, many vector DBs | Product, not a reference backend; no eval gate in CI. |
| R2R | API-first RAG backend with hybrid search (RRF), graphs, agents | Large surface; ragdesk keeps a narrow scope and adds free-tier budget guarding and a CI eval gate. |
| PrivateGPT | Local-first document Q&A | Focus is local inference; ragdesk defaults to a hosted free tier with explicit rate/budget guards, Ollama optional. |

### Free-tier facts (checked 2026-12-15 on Groq's rate-limits and models docs)
- Groq production chat models include `openai/gpt-oss-20b`, `openai/gpt-oss-120b`,
  `llama-3.1-8b-instant` and `llama-3.3-70b-versatile` (131k context).
- The published base limits for `openai/gpt-oss-20b`/`-120b` are **10 RPM, 100 RPD, 8K TPM, 200K TPD**,
  applied per organisation. (Third-party sources quoted 30 RPM / 1,000 RPD until early December 2026,
  so the limits recently tightened and may change again.)
- Groq returns `retry-after` on `429`, and `x-ratelimit-{limit,remaining,reset}-{requests,tokens}`
  headers (requests = per day, tokens = per minute).
- Groq exposes an OpenAI-compatible `/openai/v1/chat/completions` endpoint; Ollama exposes the same
  shape at `/v1/chat/completions`.

## Options considered

### A. Retrieval store
| Option | Security | Cost | Complexity | Scalability | Maintainability | Notes |
|---|---|---|---|---|---|---|
| **PostgreSQL + pgvector + built-in full-text** | Mature auth, one data store | Free; Neon/Supabase free tiers support pgvector | Low: one DB for metadata, vectors and keywords, transactional deletes | Fine to millions of chunks (HNSW) | High: SQL + Alembic | Lexical leg is `ts_rank_cd`, BM25-like rather than true BM25 |
| Qdrant/Chroma + separate metadata DB | Two systems to secure | Free self-hosted | Higher: two stores to keep consistent | Higher vector scale | Medium | Hybrid needs sparse vectors or a second index |
| SQLite + sqlite-vec + FTS5 | File-based | Free | Lowest | Single-node only | Medium | FTS5 has real BM25, but weak story for a multi-user service and free hosting |

### B. Embeddings
| Option | Cost | Footprint | Notes |
|---|---|---|---|
| **fastembed (`BAAI/bge-small-en-v1.5`, ONNX)** | Free, local | ~70 MB model, no PyTorch, fits 512 MB | Also ships rerankers for FR-S5 |
| sentence-transformers | Free, local | Pulls PyTorch (~700 MB+ CPU wheels) | Too heavy for free hosts and CI |
| Hosted embedding API | Free tiers exist but rate-limited, need keys | n/a | Breaks "embeddings cost nothing" and offline tests |

### C. Generation
| Option | Cost | Notes |
|---|---|---|
| **Groq free tier via an OpenAI-compatible HTTP client (`httpx`)** | Free, no card | Fast; tight daily limits, so a budget guard is required. The same client works for Ollama. |
| Ollama only | Free | Needs a capable local machine; can't run on a 512 MB free host |
| Groq SDK / LangChain / LlamaIndex | Free | Extra dependencies and abstraction hide the parts this project is meant to show |

### D. Web framework
FastAPI (typed, OpenAPI docs for free, async, widely known) over Flask/Litestar. SQLAlchemy 2.0 (async)
with psycopg 3 and Alembic for migrations.

## Decision

- **Python 3.12, FastAPI, Pydantic v2, pydantic-settings, Uvicorn**, managed with **uv**.
- **PostgreSQL 17 + pgvector** (HNSW, cosine) for vectors and **Postgres full-text search**
  (`tsvector` GIN, `websearch_to_tsquery`, `ts_rank_cd`) for the keyword leg, fused with
  **Reciprocal Rank Fusion (k = 60)**. True BM25 via ParadeDB `pg_search` is a stretch goal (FR-S4); the
  keyword retriever sits behind an interface so it can be swapped.
- **SQLAlchemy 2.0 async + psycopg 3 + pgvector-python**, **Alembic** migrations.
- **fastembed** with `BAAI/bge-small-en-v1.5` (384-dim) behind an `Embedder` protocol.
- **One `OpenAICompatibleProvider`** on `httpx` with configurable `base_url`, used for Groq (default
  model `openai/gpt-oss-20b`) and, as a stretch, Ollama. No vendor SDK, no LangChain/LlamaIndex.
- Model IDs and all free-tier limits are **configuration**, with defaults set to the limits above.
- Parsing: **pypdf** (PDF), **markdown-it-py** (Markdown), **BeautifulSoup** with the stdlib
  `html.parser` (HTML).
- **Docker Compose** (`pgvector/pgvector:pg17` + API) for self-hosting; **GitHub Actions** for CI with a
  Postgres service container.
- Optional free deploy: **Render free web service + Neon free Postgres** (Render's own free Postgres
  expires after 30 days). Fly.io and Koyeb no longer offer a dependable no-card free tier.

## Consequences

- Positive: one database, transactional ingestion and delete, small dependency set, runs in CI with
  real embeddings, fully offline unit tests, and the provider/retriever seams are easy to explain.
- Negative / accepted risks:
  - Groq's free tier allows ~100 answers a day for the default model. The guard makes this explicit, and
    the scheduled LLM eval is capped to stay well under it.
  - The Postgres full-text rank is not exact BM25. This is documented honestly; FR-S4 covers the upgrade.
  - The free Render instance sleeps after 15 minutes idle and the first request after that is slow
    (model load). Acceptable for a demo.
  - In-memory per-key rate limiting assumes a single API process (documented; the LLM budget itself is
    DB-backed and safe across processes).
- Follow-up: implementation milestones M0–M10 in `docs/plans/IMPLEMENTATION_PLAN.md`.

## Rejected alternatives
- **LangChain / LlamaIndex:** they would hide the chunking, fusion, prompt and citation logic that the
  project exists to demonstrate, and they add a large dependency surface.
- **sentence-transformers:** PyTorch footprint breaks NFR-08 and slows CI.
- **Separate vector database:** two stores to keep consistent for no benefit at this scale.
- **SQLite:** good for a desktop app, weaker for a multi-user self-hosted service and free Postgres hosts.
