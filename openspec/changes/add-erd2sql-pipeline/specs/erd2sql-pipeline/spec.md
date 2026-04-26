# Delta — erd2sql-pipeline

This delta introduces the entire `erd2sql-pipeline` capability. Once landed, fold these requirements into `openspec/specs/erd2sql-pipeline/spec.md` (already pre-merged in this commit; verify they match before archiving).

## ADDED Requirements

### Requirement: Single-command invocation

The pipeline is invoked as `/erd2sql <erd-file>` and accepts exactly one argument: a path to a Mermaid ERD file. Missing, empty, or malformed input aborts before Phase 1.

#### Scenario: Abort on empty ERD

- **GIVEN** `docs/db.mermaid` exists but is empty
- **WHEN** the user runs `/erd2sql docs/db.mermaid`
- **THEN** the orchestrator prints `ERD file is empty — populate it before running /erd2sql.` and exits without touching the DB

### Requirement: Phase isolation and atomicity

Each of the 7 phases is owned by a dedicated subagent and may be replayed without re-running prior phases as long as its inputs are still on disk. A failure in phase N halts phases N+1…7.

### Requirement: Container is started if down

If the dockerized PostgreSQL is not running when Phase 1 starts, the pipeline starts it via `docker compose up -d <db-service>` and waits for `pg_isready`.

### Requirement: Generated DDL is normalized to 3NF with FK indexes

Phase 2 emits SQL that satisfies 1NF/2NF/3NF and adds an index on every foreign-key column. Deliberate denormalizations are documented in the run report with a justification.

### Requirement: Migrations are Expand-only in this pipeline

Phase 3 applies only additive DDL. Drops, renames, and type-narrowing changes are stripped from the delta and listed under "Contract phase only" in the report.

#### Scenario: Reject a delta containing DROP COLUMN

- **GIVEN** Phase 2 emits a delta that contains `ALTER TABLE x DROP COLUMN y`
- **WHEN** Phase 3 runs
- **THEN** Phase 3 strips the `DROP COLUMN` statement, applies the rest, and lists the rejected line in the report

### Requirement: Postgres MCP server is auto-configured

Phase 4 ensures `.mcp.json` contains a Postgres MCP entry named `lti-postgres` whose connection string references `${DB_*}` env vars. No password literal is written to `.mcp.json`. The entry is idempotent.

### Requirement: Performance test data is never committed

Phase 5 runs all synthetic INSERTs and EXPLAIN ANALYZE statements inside a single transaction that ends in `ROLLBACK`.

#### Scenario: Verify no test data persists

- **GIVEN** Phase 5 has just completed
- **WHEN** the user runs `SELECT count(*) FROM <new-table>` in a fresh psql session
- **THEN** the count is `0`

### Requirement: Feedback loop is bounded

Phase 5 may emit feedback that re-triggers Phase 2 → Phase 3. The orchestrator caps the loop at 2 iterations. Unaddressed findings are surfaced under "Residual risks" in the report.

### Requirement: Run report exists in English Markdown

Phase 6 writes/updates `docs/report.md` with the run's metadata, ERD diff, DDL diff, normalization decisions, indexes added, perf metrics, iteration history, and residual risks. Prior runs are preserved under "Run history".

### Requirement: Orchestrator prompt is reproducible

After a successful run, `prompts/prompts-JCMM.md` resolves to the same content as `.ai/commands/erd2sql.md`.
