# CLAUDE.md

**the-abstract**: an open-source weekly arXiv ML Digest pipeline. See `objective.md` for the full product spec.

## Most important rule: use the skills, and keep them current

Before doing a task, check whether a skill covers it and use it.
When conventions, architecture or tooling change, update the relevant skill in the same change.

| Task | Skill |
|---|---|
| Review changes before shipping | `/review` |
| Commit, push, open a PR | `/commit-pr` (user-level), following the Git rules below |
| Write/refactor/review Python (backend) | `python-code-quality` |
| Write/refactor/review pytest tests | `python-unit-tests` |
| Build/debug event-driven pipeline steps | `llamaindex-workflows` |
| RAG / indexing / retrieval (Q&A) | `llamaindex-framework` |
| Parse PDFs to markdown | none: thin local `clients/parse.py` (LiteParse, no cloud) |
| Postgres / pgvector schema & queries | `supabase-postgres-best-practices` (supabase plugin) |
| React (frontend) performance & patterns | `vercel:react-best-practices` (vercel plugin) |
| Frontend UI design | `frontend-design` |

## Planning context

Before writing a plan, read the skills for the layers it touches:

- Pipeline stages, events, fan-out: `llamaindex-workflows`, plus the Architecture section below.
- Backend Python and its tests: `python-code-quality`, `python-unit-tests`.
- Schema, migrations, views, RLS: `supabase-postgres-best-practices`.
- Frontend: `frontend-design`, `vercel:react-best-practices`.
- What "done" looks like: `/review` (the checks a change must pass).

## Architecture (the one rule that shapes everything)

Monorepo. The backend is organized around **LlamaIndex Workflows**: everything that *does work* is a step; everything a step *reaches for* is a client.

```
backend/src/arxiv_digest/
├── workflows/   # digest.py: the explicit pipeline, every @step METHOD here, in order
├── steps/<stage>/   # step.py = pure async logic fn; events.py = the stage's event class
├── clients/     # llm.py, db.py, arxiv.py, parse.py, email.py, usage.py: ALL external I/O lives here
└── config.py    # Settings: loads config.toml (non-secret) + env/.env (secrets)
frontend/        # Vite + React SPA: reads Supabase directly (anon key); no backend server
```

There is no API server: the backend is purely the weekly pipeline (writes to Supabase), and the SPA reads Supabase directly. The whole thing hosts on Vercel (static SPA) + Supabase (DB) for free. The pipeline runs weekly via a GitHub Actions cron (`.github/workflows/weekly-digest.yml`): `arxiv-digest ingest` ingests *and* emails the digest (its last step). Newsletter signup is **double opt-in**: the footer form calls the `subscribe` Supabase Edge Function (Deno, in `supabase/functions/`), which records a pending row and emails a confirmation link; `confirm`/`unsubscribe` Edge Functions handle the emailed links. Those functions use the service role; the anon key can't touch the private `subscribers` table. The three functions are the *only* server-side request handlers in the project; everything else the SPA reads straight from Supabase.

- **The workflow file is the orchestration hub.** `DigestWorkflow` in `workflows/digest.py` holds every stage as a `@step` **method**, in pipeline order. Each method calls its stage's logic function, handles errors/branching, and returns the next event. Order + branching live here, readable top-to-bottom.
- **Steps are pure logic.** `steps/<stage>/step.py` is a plain `async` function (e.g. `classify_papers(papers) -> list[Paper]`) with no `@step`/workflow coupling; `events.py` holds the stage's event class. The workflow method wraps the logic's return into an event.
- **Clients own all external I/O.** A raw HTTP/SDK/SQL call inside a step's logic or a workflow method is a layer violation: it belongs in `clients/`.
- **Workflow primitives** (`ctx.send_event`, `@step(num_workers=N)`, `ctx.collect_events`, `Context[StateModel]`) go in the workflow methods, never hand-rolled `asyncio.gather`.
- **The frontend reads Supabase directly.** Papers, weekly issues, and facets come from the `papers` table (and the read-only views in `supabase/migrations/`) via the anon key + row-level security; there is no API server at all. The data-access seam is `frontend/src/data/client.ts` → `SupabaseApiClient`; components reach it only through the `src/hooks`. Derived data PostgREST can't express (per-week/per-topic counts) lives in those SQL views.

## Conventions

- **Python**: ruff (lint+format) + mypy, run via `uv`. Full type hints, no bare `Any`. Events, API bodies, and config are Pydantic models. DB row types are generated, not hand-written.
- **OSS hygiene**: this repo is public. No secrets in code (only `config.py` reads them, from env/`.env`); put non-secret config in `config.toml` and add only secrets to `.env.example`; no real personal/mailing data, sample data only. Config-drive anything a forker would change (categories, schedule, model names).

## Git

- **Base branch** is `main`. Never commit to it directly (the `no-commit-to-branch` pre-commit hook enforces this) and never push to it; branch as `feat/`, `fix/`, `refactor/`, `chore/` or `docs/` + short description, and open a PR.
- **Commits**: conventional one-liners, no scope parens, **no `Co-Authored-By` trailer**, never `--no-verify` (fix the hook failure instead), never amend. One conceptual change per commit; prerequisites (migrations, config, tooling) go in an earlier commit; backend and the frontend that consumes it are separate commits.
- **Staging**: stage specific files, never `git add -A`. Never stage `.env`/`.env.*` (except `.env.example`), credentials, keys, parsed PDFs or data dumps: this repo is public, so a pushed secret is leaked instantly.
- **PRs**: title under 70 chars in commit style; body is only a `## Summary` with short bullets. No test plan, no emoji, no generated-by footer.

## Verify before opening a PR

```bash
uv run ruff check backend && uv run mypy backend   # backend
npm --prefix frontend run typecheck                # frontend
```
