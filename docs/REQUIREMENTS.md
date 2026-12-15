# Requirements — ragdesk

IDs are stable: never renumber or reuse one. To drop a requirement, mark it `Withdrawn` and log why.

Priority: **MVP** = must ship in the first release (milestones M0–M10). **Stretch** = after the MVP.

## Functional — MVP

| ID | Requirement | Acceptance |
|---|---|---|
| FR-01 | Create, list and delete **collections** (named groups of documents). | API tests for create/list/delete; deleting cascades to documents and chunks. |
| FR-02 | Upload a **PDF** document into a collection and extract its text with page numbers. | Fixture PDF ingests; chunks carry `page_start`/`page_end`. |
| FR-03 | Upload a **Markdown** document; keep heading structure. | Chunks carry `heading_path` (e.g. `Setup > Install`). |
| FR-04 | Upload an **HTML** document; strip scripts/styles/nav, keep headings and text. | `<script>` content never appears in chunks. |
| FR-05 | Two **chunking strategies**: `fixed` (size + overlap) and `structural` (heading/paragraph-aware, size-capped). Chosen per upload, default `structural`. | Unit tests per strategy; strategy stored on the document. |
| FR-06 | Reject duplicate uploads (same SHA-256 in the same collection) with `409`. | API test. |
| FR-07 | Compute **embeddings locally** (no paid API) and store them in pgvector. | Embedder is fastembed; no network call except the one-time model download. |
| FR-08 | **Search** endpoint with modes `vector`, `keyword`, `hybrid` (RRF fusion), returning ranked chunks with scores and source metadata. | Unit tests for RRF; integration test for each mode. |
| FR-09 | **Ask** endpoint: retrieve, build a grounded prompt, call the LLM, return an answer with **numbered citations** (document, page, snippet). | Fake-LLM unit tests; citation markers map to returned citations. |
| FR-10 | Drop citation markers that don't match a supplied source; if no retrieved chunk passes the relevance threshold, answer "not found" **without calling the LLM**. | Unit tests. |
| FR-11 | **Pluggable LLM provider** interface; Groq implementation (OpenAI-compatible HTTP); fake provider for tests. | Provider chosen by `LLM_PROVIDER` env var. |
| FR-12 | **API-key auth**: keys are random, shown once, stored hashed; scopes `ingest`, `query`, `admin`; CLI to create/list/revoke. | Missing/invalid/revoked key → `401`; wrong scope → `403`. |
| FR-13 | **Per-key rate limit** (requests per minute) on all `/v1` routes. | Exceeding it → `429` with `Retry-After`. |
| FR-14 | **LLM budget guard**: enforce configurable RPM, RPD, TPM, TPD limits for the hosted provider, tracked in the DB so they survive restarts; respect upstream `429`/`retry-after`. | Over budget → `429` problem `budget-exhausted`, no upstream call made. |
| FR-15 | **Usage endpoint** (admin) showing today's LLM requests/tokens vs budget. | API test. |
| FR-16 | **Evaluation harness**: labelled question set; retrieval hit@k and MRR; faithfulness via LLM judge; JSON + Markdown report; thresholds fail the run. | `ragdesk eval retrieval` exits non-zero below threshold. |
| FR-17 | **CI**: lint, type check, unit + integration tests, retrieval eval gate on every push/PR; LLM eval (faithfulness) on schedule/manual. | GitHub Actions workflows green. |
| FR-18 | **Self-hosting** with Docker Compose (API + Postgres/pgvector), migrations applied on start. | `docker compose up` then `/readyz` returns 200. |
| FR-19 | Health (`/healthz`) and readiness (`/readyz`: DB reachable, embedder loaded) endpoints. | API tests. |
| FR-20 | List and delete documents in a collection. | API tests; delete removes chunks. |

## Functional — Stretch

| ID | Requirement |
|---|---|
| FR-S1 | **Ollama** provider (local models) via the same OpenAI-compatible client. |
| FR-S2 | Minimal **web UI** (single static page): pick collection, upload, ask, show citations. |
| FR-S3 | **Streaming** answers over Server-Sent Events. |
| FR-S4 | True **BM25** keyword leg via ParadeDB `pg_search` when the extension is available. |
| FR-S5 | Optional local **cross-encoder reranking** of fused results (fastembed rerankers). |
| FR-S6 | Asynchronous ingestion (background job + status polling) for large files. |
| FR-S7 | Public demo deployment on a free host with a read-only demo key. |

## Non-functional

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Cost | $0: open-source deps, local embeddings, free LLM tier, no credit card anywhere. |
| NFR-02 | Secrets | Only from environment; nothing secret in git; keys hashed at rest (SHA-256 of a 256-bit random secret). |
| NFR-03 | Test isolation | Unit tests make no network calls; LLM and embedder faked. |
| NFR-04 | Coverage | ≥ 85 % line coverage on `src/ragdesk` (unit + integration). |
| NFR-05 | Code quality | `ruff` clean, `mypy --strict` clean on `src/`. |
| NFR-06 | Latency | `/v1/search` p95 < 300 ms for a 5 000-chunk collection on a laptop (excluding first model load). |
| NFR-07 | Upload limits | Max 10 MB per file (configurable); only PDF/Markdown/HTML media types accepted. |
| NFR-08 | Memory | API container runs in ≤ 512 MB RAM (fits free hosting tiers). |
| NFR-09 | Retrieval quality gate | hit@5 ≥ 0.80 and MRR ≥ 0.60 on the bundled eval set (thresholds in `eval/thresholds.toml`). |
| NFR-10 | Faithfulness gate | Mean faithfulness ≥ 0.80 on the scheduled LLM eval. |
| NFR-11 | Errors | All errors return RFC 9457 `application/problem+json` with a stable `type`. |
| NFR-12 | Observability | Structured JSON logs with request ID; no document text or keys in logs. |
| NFR-13 | Portability | Python 3.12, Linux/macOS, Postgres 16+ with pgvector ≥ 0.7. |

## Open questions
- None blocking. Groq free-tier model IDs and limits change often, so both are configuration, not code
  (see ADR 0001).

## Change log
- 2026-12-15: Initial requirements (MVP + stretch).
