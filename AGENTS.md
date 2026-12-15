# AGENTS.md — instructions for coding agents

This repository is **ragdesk**, a self-hostable "chat with your docs" API (FastAPI + PostgreSQL/pgvector,
local embeddings, pluggable LLM providers). Design work is finished; your job is to implement it.

## Read first, in this order
1. `docs/plans/IMPLEMENTATION_PLAN.md` — the ordered milestones and tasks. This is your work queue.
2. `docs/ARCHITECTURE.md` — components, interfaces, API contracts, data model, error and security model.
3. `docs/REQUIREMENTS.md` — requirement IDs (`FR-*`, `NFR-*`) that tasks reference.
4. `docs/decisions/` — accepted ADRs. Do not contradict an accepted ADR; if one looks wrong, stop and
   write the problem down under "Open issues" in the implementation plan instead of working around it.

## How to work
- Work **milestone by milestone, task by task**, in the order given. Do not start a milestone until every
  task in the previous one is ticked (stretch milestones excepted).
- Implement exactly the signatures, file paths and behaviour the task specifies. If a signature must
  change, update `docs/ARCHITECTURE.md` and the plan in the same change and say why.
- **Every change ships with unit tests.** Write the named tests listed in the task (same names), plus any
  extra edge-case tests you need. Unit tests must not touch the network: use the fake LLM provider,
  the fake embedder and `respx`/`httpx.MockTransport` for HTTP.
- Integration tests that need PostgreSQL are marked `@pytest.mark.integration` and are skipped when
  `DATABASE_URL` is not set.
- Before ticking a task, **run its acceptance command and make sure it passes**, then run the full suite:
  ```bash
  uv sync
  uv run ruff check . && uv run ruff format --check .
  uv run mypy src
  uv run pytest -q
  ```
- Tick the task's checkbox in `docs/plans/IMPLEMENTATION_PLAN.md` in the same commit as the work.
  Keep the plan's checklist accurate: never tick something that is not done and verified.
- Small, focused commits using Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `ci:`, `chore:`),
  ideally one task per commit, with the task ID in the message (e.g. `feat(ingest): M2-T3 markdown parser`).

## Hard rules
- **No secrets in the repo.** Configuration comes from environment variables (see `.env.example`).
  Never commit `.env`, API keys, tokens or real credentials, not even in tests (use obviously fake values).
- **No personal or machine-specific paths** (no home directories, usernames or absolute local paths)
  in code, docs, tests or config.
- **Free tiers only.** No dependency or service that costs money or needs a credit card. Embeddings run
  locally. Hosted LLM use must stay inside the configured free-tier budget (see the budget guard).
- Dependencies are added with `uv add` (runtime) or `uv add --dev` (dev only) and must be open source.
  Prefer the libraries already chosen in the architecture doc over adding new ones.
- Python 3.12, fully type-annotated, `ruff` and `mypy --strict` clean for `src/`.
- Never log API keys, document contents or full prompts at INFO level or above.

## Commands
| Purpose | Command |
|---|---|
| Install | `uv sync` |
| Lint / format | `uv run ruff check . && uv run ruff format --check .` |
| Type check | `uv run mypy src` |
| Unit tests | `uv run pytest -q -m "not integration"` |
| All tests (needs Postgres) | `docker compose up -d db && DATABASE_URL=... uv run pytest -q` |
| Migrations | `uv run alembic upgrade head` |
| Run API | `uv run ragdesk serve` |
| Retrieval eval | `uv run ragdesk eval retrieval` |
