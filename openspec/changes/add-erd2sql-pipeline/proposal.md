# Change: add-erd2sql-pipeline

## Status

Proposed — implementation in progress (this commit).

## Why

The repository carries a Mermaid ERD at `docs/db.mermaid` and a Prisma schema at `backend/prisma/schema.prisma`. There is no automation that turns the ERD into safe, normalized, indexed migrations against the dockerized PostgreSQL — so the two artifacts drift, and any change is a manual, error-prone exercise (forget an FK index, accidentally drop a column on a hot table, leave test data in `dev`).

We want a single command — `/erd2sql <erd-file>` — that:

1. Knows the live state of the codebase and DB.
2. Translates the ERD into normalized SQL with FK indexes (3NF).
3. Applies the change as an Expand-only Prisma migration.
4. Sets up an MCP server so we can poke the DB through the same agent host.
5. Stress-tests the new schema with native PostgreSQL instrumentation, all inside a rolled-back transaction.
6. Iterates the design (capped at 2 loops) when the perf data shows missing indexes or redundant columns.
7. Writes a run report and persists its own prompt for reproducibility.

## What changes

- **New capability:** `erd2sql-pipeline` (see spec delta in `specs/erd2sql-pipeline/spec.md`).
- **No change** to the `database-schema` capability in this proposal — that capability evolves whenever someone runs `/erd2sql` against an updated ERD; each run is its own change.

## Impact

- **Affected code:** none of the runtime app code. The proposal adds tooling and documentation.
- **New artifacts:**
  - `.ai/{commands,agents,skills,rules}/*.md` — canonical prompts (single source of truth)
  - `.claude/`, `.cursor/`, `.github/`, `prompts/` — symlinks into `.ai/` for IDE portability
  - `openspec/` — this spec system
  - `docs/report.md` — runtime report template (populated on first run)
- **Operational risk:** very low — the pipeline is opt-in (manual `/erd2sql` invocation). It does not run on commit/CI by default.
- **Reversibility:** removing `.ai/`, `.claude/`, `.cursor/`, `.github/`, `prompts/`, and `openspec/` reverts the change. No DB state is touched until someone runs `/erd2sql`.
