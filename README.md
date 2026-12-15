# ragdesk

**Status: architecture/planning — implementation in progress**

A self-hostable "chat with your docs" service. Upload PDFs, Markdown and HTML into a collection, then
ask questions over HTTP and get answers that **cite the exact passages they came from**. It is built to
run on a laptop or a free-tier host for $0: embeddings are computed locally, and generation uses Groq's
free tier (or a local Ollama model) behind a pluggable provider interface.

## The problem

Most "chat with your PDF" demos stop at "it answered something". They don't tell you whether retrieval
found the right passage, whether the answer is actually supported by the sources, or what happens when
the free API quota runs out. ragdesk treats those as first-class features:

- **Grounded answers.** Every answer carries numbered citations that map back to a document, page and
  character range. Citations the model invents are dropped. If nothing relevant is retrieved, the
  service says so instead of calling the LLM.
- **Hybrid retrieval.** Keyword search (PostgreSQL full-text) and vector search (pgvector) are fused
  with Reciprocal Rank Fusion, so both exact terms ("ERR_4012") and paraphrases are found.
- **Measured quality.** An evaluation harness scores retrieval hit-rate and MRR on a labelled question
  set on every pull request, and answer faithfulness (LLM-as-judge) on a scheduled run.
- **Free-tier safety.** Per-key rate limits and a token/request budget guard keep usage under the
  provider's free-tier limits and fail with a clear `429` instead of a surprise.

## Who it is for

- Developers and small teams who want a private Q&A API over their own docs (runbooks, specs, notes)
  without sending files to a third-party SaaS or paying for embeddings.
- People learning retrieval-augmented generation who want a small, readable, tested reference.

## Planned features

| Area | Planned |
|---|---|
| Ingestion | PDF, Markdown and HTML upload; two chunking strategies (fixed-size with overlap, structure-aware by heading/paragraph); duplicate detection by content hash |
| Embeddings | Local, free: `fastembed` with `BAAI/bge-small-en-v1.5` (ONNX, CPU, 384-dim) |
| Storage | PostgreSQL 17 + pgvector (HNSW index) + full-text `tsvector` (GIN index) |
| Retrieval | `vector`, `keyword` and `hybrid` (RRF) modes |
| Generation | Provider interface; Groq (OpenAI-compatible API) by default, Ollama optional; fake provider for tests |
| Answers | Numbered citations with document, page and snippet; "not found in the documents" fallback |
| Security | API-key auth (hashed keys, scopes), per-key rate limiting, upload size/type limits |
| Budget | Daily and per-minute request/token budget for the hosted LLM, tracked in the database |
| Evaluation | Retrieval hit@k and MRR gate in CI; faithfulness score with an LLM judge in a scheduled workflow |
| Ops | Docker Compose for self-hosting, Alembic migrations, health/readiness endpoints, structured logs |
| Stretch | Streaming answers (SSE), minimal web UI, true BM25 via ParadeDB `pg_search`, reranking |

## Planned usage

> **Planned** — none of the commands below work yet. See `docs/plans/IMPLEMENTATION_PLAN.md`.

```bash
# planned: start Postgres + the API
cp .env.example .env            # add GROQ_API_KEY (free, no card) or set LLM_PROVIDER=ollama
docker compose up -d

# planned: create an API key
docker compose exec api ragdesk keys create --name me --scopes ingest,query

# planned: create a collection, upload a document, ask a question
curl -X POST localhost:8000/v1/collections -H "Authorization: Bearer $KEY" \
     -H "Content-Type: application/json" -d '{"name": "handbook"}'
curl -X POST localhost:8000/v1/collections/$COLLECTION_ID/documents -H "Authorization: Bearer $KEY" \
     -F file=@handbook.pdf
curl -X POST localhost:8000/v1/ask -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
     -d '{"collection_id": "'$COLLECTION_ID'", "question": "How do I rotate the signing key?"}'
```

## Similar projects and how ragdesk differs

- **Onyx (formerly Danswer)** and **AnythingLLM** are full products with many connectors, a UI and
  multi-user workspaces. ragdesk is a small API-first service you can read in an afternoon.
- **R2R** is a feature-rich RAG backend (knowledge graphs, agents). ragdesk deliberately keeps a narrow
  scope and focuses on evaluation, citation correctness and free-tier budget control.
- **PrivateGPT** focuses on fully local inference. ragdesk runs locally too (Ollama), but its default is
  a hosted free tier with explicit rate and budget guards.

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [ADR 0001 — Stack](docs/decisions/0001-stack-fastapi-pgvector-fastembed-groq.md)
- [Implementation plan](docs/plans/IMPLEMENTATION_PLAN.md)

## License

MIT — see [LICENSE](LICENSE).
