---
name: mermaid-erd-parsing
description: Parse a Mermaid erDiagram block into entities, attributes, PK/FK markers, and cardinalities. Use when converting an ERD file to DDL or to a Prisma schema.
---

# Mermaid `erDiagram` parsing reference

## Block shape

```mermaid
erDiagram
    CANDIDATE ||--o{ APPLICATION : "applies to"
    CANDIDATE {
        bigint   id PK
        varchar  email "unique"
        varchar  first_name
        varchar  last_name
    }
    APPLICATION {
        bigint   id PK
        bigint   candidate_id FK
        varchar  status
        timestamp created_at
    }
```

## Cardinality glyphs

| Left | Symbol | Right | Meaning |
|---|---|---|---|
| `\|\|` | `--` | `\|\|` | one — one (mandatory both sides) |
| `\|\|` | `--o{` | (any) | one — zero-or-many (1:N) |
| `\|o` | `--o{` | (any) | zero-or-one — zero-or-many |
| `}o` | `--o{` | `o{` | many — many (warns: needs join table) |

## Attribute markers

- `PK` → primary key (single or composite when on multiple lines)
- `FK` → foreign key — referenced entity inferred from a sibling relationship line
- Quoted trailing string is a **comment**, not a constraint, EXCEPT the literal string `"unique"` which is treated as `UNIQUE`

## Type mapping (Mermaid → PostgreSQL → Prisma)

| Mermaid | PostgreSQL | Prisma |
|---|---|---|
| `int` | `INTEGER` | `Int` |
| `bigint` | `BIGINT` | `BigInt` |
| `serial` | `SERIAL` | `Int @default(autoincrement())` |
| `bigserial` | `BIGSERIAL` | `BigInt @default(autoincrement())` |
| `varchar` (no len) | `VARCHAR(255)` | `String @db.VarChar(255)` |
| `varchar(N)` | `VARCHAR(N)` | `String @db.VarChar(N)` |
| `text` | `TEXT` | `String` |
| `boolean` | `BOOLEAN` | `Boolean` |
| `timestamp` | `TIMESTAMP` | `DateTime` |
| `timestamptz` | `TIMESTAMPTZ` | `DateTime @db.Timestamptz` |
| `date` | `DATE` | `DateTime @db.Date` |
| `numeric(p,s)` | `NUMERIC(p,s)` | `Decimal @db.Decimal(p,s)` |
| `uuid` | `UUID` | `String @db.Uuid` |
| `jsonb` | `JSONB` | `Json` |

Default for unknown types → `TEXT` / `String`. Emit a warning to stdout listing unmapped types.

## Many-to-many handling

If a relationship is `}o--o{`, **synthesize a join table** named `<left>_<right>` (alphabetical) with `(left_id, right_id)` as a composite PK and FKs to both sides. Note the synthesis in the normalization decisions output.

## Self-references

`EMPLOYEE ||--o{ EMPLOYEE : "manages"` → add `manager_id BIGINT REFERENCES employee(id) NULL`. The label becomes the relation comment.

## Things to reject

- Free-text outside `erDiagram { ... }`
- Attributes with no type
- Two PKs on the same entity that aren't on consecutive lines (composite PK syntax requires them grouped)
- A `FK` attribute with no matching relationship line
