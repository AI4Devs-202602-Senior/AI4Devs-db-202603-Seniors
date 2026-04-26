---
name: expand-contract-migrations
description: Apply the Expand-Contract pattern to Prisma + PostgreSQL migrations. Use when introducing additive schema changes that must remain backwards-compatible with the running app.
---

# Expand-Contract for Prisma + PostgreSQL

## Why

A single deploy that drops or renames a column breaks any process still running the old code (CI runners, in-flight requests, the previous version during a rolling deploy). Splitting the change in two phases keeps every intermediate state runnable.

## The two phases

### Expand (this run — `/erd2sql` Phase 3)

**Allowed:**
- `CREATE TABLE`
- `ADD COLUMN ... NULL` (no `NOT NULL` without a default — backfill comes between Expand and Contract)
- `ADD COLUMN ... DEFAULT <expr>` for new tables only — adding a non-null default to an existing table rewrites every row in PG and locks it
- `CREATE INDEX CONCURRENTLY` (Prisma migrate runs DDL in a transaction by default; for huge tables, use `--create-only` and edit the SQL to `CONCURRENTLY` outside a transaction)
- `ADD CONSTRAINT ... NOT VALID` then later `VALIDATE CONSTRAINT` (cheap during Expand, expensive validation during Contract)

**Forbidden:**
- `DROP TABLE` / `DROP COLUMN`
- `ALTER COLUMN ... TYPE` (when the cast is non-trivial)
- `RENAME` (rename = drop + add from the app's perspective)
- `NOT NULL` on existing columns without an already-backfilled default

### Backfill (between Expand and Contract — out of `/erd2sql` scope)

Application or one-off script writes to both old and new locations; reads still go to old. Once historical rows are caught up, the next migration can switch reads.

### Contract (a future `/erd2sql` invocation, manually triggered)

- Drop now-unused columns/tables
- Tighten nullability after backfill is verified
- Drop "compat" code paths
- Validate the `NOT VALID` constraints

`/erd2sql` does NOT auto-Contract. The orchestrator surfaces "rejected because Contract-only" lines in its report so a human can plan the contract step.

## Prisma-specific gotchas

- `prisma migrate dev` wraps DDL in a transaction. `CREATE INDEX CONCURRENTLY` cannot run inside a transaction — for those, generate with `--create-only`, then hand-edit the SQL.
- `@unique` on a new column with backfilled-non-unique data → migration succeeds but data integrity is broken. Only add `@unique` to columns that are unique AT TIME OF MIGRATION.
- Prisma's `@map` lets you rename in the schema without renaming in the DB (Expand-safe). Use it instead of an actual SQL rename.
- The `prisma migrate dev` command also runs the seed by default — pass `--skip-seed` from automation.

## Output expectations from `prisma-migrator`

After running:

1. The migration file under `backend/prisma/migrations/<ts>_expand_<change-id>/migration.sql` contains only Expand-safe DDL.
2. `_prisma_migrations` row exists with status `applied`.
3. `npx prisma generate` succeeds — TS types include the new fields.
4. The append-only `backend/prisma/migrations/.expand-log` has a new entry.
