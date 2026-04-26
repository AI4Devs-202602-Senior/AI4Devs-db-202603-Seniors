---
description: Project-wide invariants for any DB schema work driven by /erd2sql. Loaded by every IDE assistant in this repo.
globs: ["backend/prisma/**", "docs/db.mermaid", "docs/report.md", ".ai/**", "openspec/**"]
alwaysApply: true
---

# ERD2SQL conventions (repo-wide)

## Naming

- **Tables / models:** `snake_case` in DDL, `PascalCase` singular in Prisma (`candidate` ↔ `Candidate`)
- **Columns / fields:** `snake_case` in DDL, `camelCase` in Prisma — use `@map`/`@@map` to bridge
- **Primary keys:** `id BIGSERIAL` unless ERD explicitly says otherwise
- **Foreign keys:** `<referenced_table>_id`
- **Indexes:** `ix_<table>_<col1>[_<col2>]`
- **Unique constraints:** `uq_<table>_<col>`
- **Migration names:** `expand_<utc-ts>_<short-slug>` or `contract_<utc-ts>_<short-slug>`

## Schema invariants

1. **3NF by default.** Deviations require an explicit, written justification in the run report.
2. **Index every FK.** Postgres does not auto-index FKs; cascading deletes degrade without it.
3. **No `NOT NULL` on `ADD COLUMN` for non-empty tables** without a backfill plan in the same run report.
4. **Never `DROP` in `/erd2sql`.** Drops belong to a future Contract migration created by a human.
5. **`@unique` only on already-unique data.** Adding a unique on data with duplicates fails the migration silently from the app's perspective (it succeeds but the next insert blows up).

## Migration workflow

- Always run `prisma migrate dev` from the **project root**, not `backend/` — `package.json#prisma.schema` resolves the path.
- Always pass `--skip-seed` from automation.
- Never run `prisma migrate reset`, `db push --accept-data-loss`, or `migrate resolve --applied` without an explicit human ack.

## Test data policy

- Synthetic data created during `/erd2sql` Phase 5 lives only inside an uncommitted transaction. The keyword `COMMIT` must not appear in any Phase 5 SQL block.
- Seed data (`prisma/seed.ts`) is OUT of scope for `/erd2sql` — it is shipped separately.

## Secret hygiene

- `.env` is the single source of truth for DB credentials. `.mcp.json` references `${DB_*}` placeholders, never literals.
- Do not commit `docs/report.md` snippets that contain raw connection strings — redact passwords as `***`.

## Single-source-of-truth for prompts

- Canonical prompts live in `.ai/`. The `.claude/`, `.cursor/`, `.github/`, and `prompts/` directories are symlinks. Edit the canonical file in `.ai/`; do not edit symlink targets.
