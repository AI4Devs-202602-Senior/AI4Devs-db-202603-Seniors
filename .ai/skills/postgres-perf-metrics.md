---
name: postgres-perf-metrics
description: Use Postgres' native instrumentation (EXPLAIN, pg_stat_*, auto_explain) to measure query performance and detect missing indexes, redundant columns, and over-normalized 1:1 splits. Use during db-tester and to interpret its output.
---

# Postgres performance instrumentation cheat sheet

## EXPLAIN

Run `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` — `ANALYZE` actually executes the query (so wrap in a rolled-back transaction), `BUFFERS` reports cache vs disk, `FORMAT JSON` is parseable.

Top-level fields to read:

| Field | What it means | Threshold to flag |
|---|---|---|
| `Node Type: Seq Scan` on a table > 1k rows with a WHERE clause | Missing index | Flag every time |
| `Total Cost` | Planner's cost estimate | > 1000 for a single-row lookup is suspicious |
| `Actual Rows` vs `Plan Rows` | Off by > 10x → bad statistics | Suggest `ANALYZE <table>` |
| `Shared Hit Blocks` vs `Shared Read Blocks` | Cache effectiveness | High Read with low Hit on a hot table → undersized shared_buffers (out of `/erd2sql` scope, just note) |
| `Rows Removed by Filter` | Index returned more rows than the filter kept | Index isn't selective enough; consider composite or partial index |

## pg_stat_user_tables

```sql
SELECT relname, seq_scan, seq_tup_read, idx_scan, idx_tup_fetch,
       n_tup_ins, n_tup_upd, n_tup_del, n_live_tup, n_dead_tup
FROM pg_stat_user_tables
WHERE schemaname = 'public';
```

Diff before/after the test workload. Signals:

- High `seq_scan` with low `idx_scan` on a tested table → confirm with EXPLAIN, then `missingIndexes`.
- `n_dead_tup` growing fast → not a schema issue per se but worth noting in the report.

## pg_stat_user_indexes

```sql
SELECT relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public';
```

`idx_scan = 0` for an index that EXISTS but was never hit during testing → either the test workload is wrong, or the index is unused (consider removing in a future Contract phase — flag as residual risk, do not auto-drop).

## pg_stat_statements (if available)

If `shared_preload_libraries` includes `pg_stat_statements` (not the case for the default `postgres` Docker image), you also have:

```sql
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 10;
```

Check for it first:

```sql
SELECT name FROM pg_available_extensions WHERE name = 'pg_stat_statements';
```

If absent, skip — do not try to install extensions in `/erd2sql`.

## auto_explain

Out of scope for this pipeline (requires server config), but mention in the report's "Recommended next steps" if a query's per-call cost looks unstable across iterations.

## Decision rubric (used by `db-tester`)

```
seq_scan_count > 0 AND row_count > 1000 AND has_where_clause(plan)
  → emit missingIndexes for the WHERE columns

cardinality(column) == 1 AND not_in_constraint(column)
  → emit redundantColumns

table.row_count == joined_table.row_count
  AND table has no columns beyond joined_table's PK + 1 attribute
  → emit denormalize (suggest collapsing the 1:1)

total_cost > 1000 AND result_rows == 1
  → emit missingIndexes (probably an unindexed PK lookup variant)
```
