# Project context — LTI Talent Tracking System

## Purpose

Applicant tracking platform with a candidate-centric data model. The repository at hand focuses on the **database layer** and the agentic tooling that maintains it.

## Tech stack

| Layer | Choice |
|---|---|
| Database | PostgreSQL (Docker, official `postgres` image) |
| ORM | Prisma 5.13 |
| Runtime | Node.js (TypeScript) — backend at `backend/` |
| API | Express 4 + Swagger |
| Frontend | React (out of scope for `/erd2sql`) |
| Spec framework | OpenSpec (this folder) |
| Agent host | Claude Code (canonical), portable to Cursor / VS Code / Antigravity via `.ai/` symlinks |

## Conventions

See `.ai/rules/erd2sql-conventions.md` for the authoritative naming, migration, and secret-hygiene rules. Highlights:

- 3NF by default; deviations must be justified in the run report.
- Expand-Contract migrations only — `/erd2sql` never drops.
- All MCP / agent secrets reference `${DB_*}` env vars, never literals.

## Folder layout that matters for OpenSpec

| Path | Role |
|---|---|
| `backend/prisma/schema.prisma` | Authoritative ORM schema (Prisma) |
| `backend/prisma/migrations/` | Applied migrations (immutable) |
| `docs/db.mermaid` | Source ERD — input to `/erd2sql` |
| `docs/report.md` | Run-by-run pipeline output |
| `.ai/` | Canonical agent prompts (single source of truth) |
| `openspec/` | This spec system |

## How specs map to deliverables

- A spec capability under `openspec/specs/<id>/spec.md` describes an observable behaviour of the system.
- A change proposal under `openspec/changes/<id>/` describes a delta to one or more specs and the tasks to land it.
- Once a change is deployed, its delta merges into the live spec and the change folder is archived.
