# ERD2SQL run report

This file is the running log of every `/erd2sql <erd-file>` invocation against this repository.
The newest run is at the top of `## Run history`. The `## Latest run` section is overwritten each time and mirrors the most recent entry.

## Run history

_(no runs yet — this section is appended to on every successful `/erd2sql` invocation)_

## Latest run

_(this section is populated on first invocation by the `report-writer` subagent)_

### Metadata

| Field | Value |
|---|---|
| Timestamp (UTC) | _(populated)_ |
| ERD file | _(populated)_ |
| Iterations | _(populated)_ |
| Migration name | _(populated)_ |
| MCP server | `lti-postgres` |

### ERD diff

```diff
(populated — Mermaid before → after)
```

### DDL diff

Staging SQL: `backend/prisma/migrations/_staging/<ts>_erd2sql.sql`

```sql
-- (populated)
```

### Normalization decisions

_(populated — bullet list of 1NF/2NF/3NF refactors and any deliberate denormalizations with justification)_

### Indexes added

_(populated — `ix_<table>_<col>` list)_

### Performance metrics

| Query | Plan | Total cost | Rows | Buffers | Index used? |
|---|---|---|---|---|---|
| _(populated)_ | | | | | |

### Feedback iterations

_(populated — one block per iteration showing the JSON feedback emitted by `db-tester` and the resulting Phase 2 adjustments)_

### Residual risks

_(populated — anything Phase 5 surfaced but the orchestrator did not act on, e.g. denormalization candidates, unused-index suggestions, hit-the-2-iteration-cap items)_
