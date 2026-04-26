---
name: erd2sql
description: Update the dockerized PostgreSQL schema from a Mermaid ERD via a 7-phase Expand-Contract pipeline.
argument-hint: <erd-file>
---

# /erd2sql `<erd-file>`

Orchestrator. Drives a 7-phase ERD → SQL → Prisma → MCP → Test → Optimize → Report pipeline. Delegates each phase to a dedicated subagent so phases are atomic, parallelizable, and individually replayable.

> Invocation parity: `/erd2sql <erd-file>` is the IDE-portable equivalent of `ERD2SQL@<erd-file>`.

## Inputs

- `$1` — path to a Mermaid ERD file (e.g., `docs/db.mermaid`).

## Pre-flight (run before Phase 1)

Abort with a single-line reason if any of these fail:

1. `$1` exists, is non-empty, and parses as a Mermaid `erDiagram` block.
2. Repo contains `docker-compose.yml`, a `.env` with `DB_USER`/`DB_PASSWORD`/`DB_NAME`/`DB_PORT`/`DATABASE_URL`, and a Prisma schema (per `package.json#prisma.schema`).
3. The current working tree is clean OR the user has explicitly opted in to dirty-tree runs (`--allow-dirty`). Migrations on top of uncommitted work make rollback noisy.

## Phase plan

### Phase 1 — Inspect codebase + DB  →  agent `db-inspector`

**Input:** project root.
**Output (JSON):** `{dbProvider, dbHost, dbPort, dbUser, dbPassword, dbName, prismaSchemaPath, currentModels[], containerRunning, containerName}`.
If `containerRunning=false`, the agent runs `docker compose up -d db` and waits for `pg_isready`.

### Phase 2 — Convert ERD → normalized SQL  →  agent `erd-to-sql`

**Input:** ERD content from `$1`, current Prisma models from Phase 1, optional `feedback` from Phase 5.
**Output:**
- `backend/prisma/migrations/_staging/<utc-timestamp>_erd2sql.sql` (raw DDL preview, not yet applied)
- A Prisma schema delta proposal printed to stdout
Must apply 3NF and add indexes per skill `postgres-3nf-normalization`.

### Phase 3 — Apply Prisma migration (Expand)  →  agent `prisma-migrator`

**Input:** Prisma schema delta from Phase 2.
**Action:** Apply the **Expand** half of Expand-Contract per skill `expand-contract-migrations` — this run only **adds** tables/columns/indexes; it never drops or renames in place. Generates the migration with `npx prisma migrate dev --name expand_<change-id>` and regenerates the client.

### Phase 4 — Configure Postgres MCP  →  agent `mcp-configurer`

**Parallelizable:** may start as soon as Phase 1 finishes (does not depend on Phase 2/3).
**Input:** connection details from Phase 1.
**Action:** Register a Postgres MCP server in `.mcp.json` per skill `mcp-postgres-setup`. Reference `${DB_*}` env vars — never inline secrets.

### Phase 5 — Ephemeral test data + perf check  →  agent `db-tester`

**Input:** new tables from Phase 2, MCP server name from Phase 4.
**Action sequence (single transaction, never committed):**
1. `BEGIN;`
2. Insert representative synthetic rows into the new tables (volumes large enough to defeat seq-scan-on-tiny-table noise — target 1k–10k rows per leaf table).
3. Snapshot `pg_stat_user_tables` / `pg_stat_user_indexes`.
4. Run `EXPLAIN (ANALYZE, BUFFERS)` on each canonical read path implied by the ERD (FK joins, common filters).
5. Re-snapshot stats, compute deltas.
6. `ROLLBACK;`

**Feedback loop:** if metrics indicate missing indexes, redundant columns, or a denormalization win, emit a `feedback` object and re-trigger Phase 2 → Phase 3. **Hard cap: 2 feedback iterations** to prevent loops.

### Phase 6 — Report  →  agent `report-writer`

**Input:** artifacts from Phases 1–5.
**Output:** `docs/report.md` (English, Markdown), populated from the template at that path. Sections: change summary, ERD diff, DDL diff, normalization decisions, indexes added, perf metrics table, iterations performed, residual risks.

### Phase 7 — Persist this prompt

If `prompts/prompts-JCMM.md` is not already a symlink to `.ai/commands/erd2sql.md`, write/replace it so this orchestrator is reproducible from the prompts directory.

## Failure handling

- Any phase failure → abort the pipeline; report the phase + cause + suggested next step. Do not auto-retry except via the Phase 5 feedback loop.
- Never run `prisma migrate reset` automatically.
- Never `COMMIT;` Phase 5 test data.
- If Phase 3 creates a migration but Phase 5 fails, the migration stays — the **Contract** half is a follow-up `/erd2sql` invocation, not an auto-rollback.

## Success criteria

- All ERD entities exist as live PostgreSQL tables with FKs and indexes.
- Prisma client regenerated and compiles.
- `docs/report.md` updated with this run's metrics.
- No data committed in Phase 5.
- `prompts/prompts-JCMM.md` resolves to the canonical command.
