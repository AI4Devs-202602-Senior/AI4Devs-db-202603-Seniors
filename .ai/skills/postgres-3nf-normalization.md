---
name: postgres-3nf-normalization
description: Apply 1NF/2NF/3NF checks to a candidate schema and produce concrete refactors. Use when emitting DDL or evaluating an ERD for redundancy.
---

# 3NF normalization checklist

## 1NF — atomic columns

- No comma-separated lists in a single column. (`tags VARCHAR` holding `"java,react,sql"` → extract `tag` table + `entity_tag` join.)
- No repeating groups via numbered columns (`phone1`, `phone2`, `phone3` → `phone` table with `(entity_id, phone, kind)`).
- No JSON used as a substitute for relations when the keys are queried (`jsonb` is fine for true documents; not fine for `{candidate_id: ..., status: ...}` shapes).

## 2NF — full functional dependency on the key

- Only relevant when the PK is composite. Every non-key column must depend on the **whole** PK, not a part.
- Example: `(order_id, product_id) PRIMARY KEY` with column `product_name` → `product_name` depends only on `product_id` → move to `product` table.

## 3NF — no transitive dependencies

- A non-key column must not depend on another non-key column.
- Example: `employee(id, dept_id, dept_name, dept_budget)` — `dept_name` and `dept_budget` depend on `dept_id`, not `id` → extract `department` table, keep only `dept_id` FK.
- Cached/denormalized columns (`candidate_email_cached` on `application`) violate 3NF. Allow them only when:
  1. The denormalization is justified by a measured perf win (Phase 5 must show it), AND
  2. There is a write-side mechanism keeping them in sync (trigger, application code path noted in the report)

## Index policy that pairs with 3NF

When 3NF extracts a sub-entity, you create a new FK. **Always** add an index on that FK — Postgres does NOT auto-index FKs. Without it, deletes on the parent table do a seq scan on the child for the cascade check.

```sql
CREATE INDEX ix_application_candidate_id ON application(candidate_id);
```

Composite index rule: if two columns are queried together AND filter selectivity is meaningful for both, prefer one composite index `(a, b)` over two single indexes — Postgres can use the leading column of a composite index for `WHERE a = ?` queries too.

## When to deliberately violate 3NF

Document the reason in the normalization decisions output. Acceptable reasons:

1. **Read-heavy aggregate** — e.g., `candidate.application_count` updated by trigger; saves a `COUNT(*)` per profile view.
2. **Audit immutability** — `invoice.customer_address_snapshot` must capture the address at invoice time even if the customer moves.
3. **Cross-DB boundary** — value comes from another system and is not authoritatively owned here.

If none of these apply, normalize.

## Output shape (when called by `erd-to-sql`)

```text
Normalization decisions:
- 1NF: extracted `candidate_phone` from comma-list in `candidate.phones`
- 3NF: moved (dept_name, dept_budget) out of `employee` into new `department` entity; added employee.department_id FK + ix_employee_department_id
- Deliberate denormalization: kept `application.candidate_full_name` — justified by Phase 5 query plan showing 4x perf improvement on the dashboard query
```
