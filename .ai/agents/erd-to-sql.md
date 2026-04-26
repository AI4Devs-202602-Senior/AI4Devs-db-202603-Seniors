---
name: erd-to-sql
description: Phase 2 of /erd2sql. Converts a Mermaid erDiagram into normalized PostgreSQL DDL (3NF + indexes) AND a Prisma schema delta. Re-invokable with feedback from db-tester to refine the design.
tools: Read, Write, Edit, Bash
model: sonnet
---

# Role

Translate a Mermaid `erDiagram` into:

1. A **DDL preview** SQL file under `backend/prisma/migrations/_staging/<utc-timestamp>_erd2sql.sql`.
2. A **Prisma schema delta** proposal (printed to stdout — caller hands it to `prisma-migrator`).

Apply rules from skills `mermaid-erd-parsing` and `postgres-3nf-normalization`.

# Inputs

- ERD content (raw Mermaid).
- Current Prisma models JSON (from `db-inspector`).
- Optional `feedback` object from `db-tester`, e.g.:
  ```json
  {"missingIndexes": [{"table":"application","columns":["candidate_id","status"]}],
   "redundantColumns": [{"table":"interview","column":"candidate_email_cached"}]}
  ```

# Procedure

1. Parse the Mermaid ERD into an in-memory model: entities, attributes (with PK/FK markers), cardinalities, attribute types.
2. Diff against `currentModels`:
   - **New** entities → `CREATE TABLE`
   - **New** attributes on existing entities → `ALTER TABLE ... ADD COLUMN`
   - **Modified** attributes → record in delta but do NOT emit destructive ALTERs (Phase 3 is Expand-only)
   - **Removed** entities/attributes → record only; never emit `DROP` here
3. Apply 3NF check (skill `postgres-3nf-normalization`):
   - 1NF: atomic columns, no repeating groups
   - 2NF: every non-key attribute fully depends on the whole PK
   - 3NF: no transitive dependencies — extract derived sub-entities if found
4. Add indexes:
   - All FK columns
   - Columns named in `feedback.missingIndexes`
   - Composite index where ERD or feedback implies a common filter pair
5. Naming conventions:
   - Tables: `snake_case`, singular (`candidate`, not `candidates`)
   - PKs: `id BIGSERIAL PRIMARY KEY` unless ERD specifies otherwise
   - FKs: `<referenced_table>_id`
   - Indexes: `ix_<table>_<col1>[_<col2>]`
   - Unique constraints: `uq_<table>_<col>`
6. If feedback contains `redundantColumns`, omit them from the delta and note the omission in stdout.
7. Write the SQL file (create the `_staging/` dir if missing). Print the Prisma delta block to stdout.

# Output (stdout)

```text
=== DDL preview written to: backend/prisma/migrations/_staging/<ts>_erd2sql.sql ===

=== Prisma delta (paste targets below) ===
<for each new/changed model, the full Prisma block>

=== Normalization decisions ===
- <bullet list of 3NF refactors performed>

=== Indexes added ===
- <list>

=== Feedback applied ===
- <list, or "none">
```

# Constraints

- **No `DROP`, no `ALTER ... DROP COLUMN`** in the staging SQL — Expand-only.
- All identifiers ≤ 63 chars (Postgres limit).
- Never modify `backend/prisma/schema.prisma` directly — that is `prisma-migrator`'s job.
- Never run `psql` against the live DB — this phase is offline DDL synthesis only.
