# Capability: database-schema

The persistent data model for the LTI talent tracking system, owned by Prisma against a dockerized PostgreSQL.

## Requirements

### Requirement: Candidate identity is unique by email

A candidate is identified by a unique, case-sensitive email. Two candidate records cannot share an email address.

- The `Candidate` model has a `UNIQUE` constraint on `email`.
- Insert attempts that violate uniqueness must fail at the database layer, not the application layer.

#### Scenario: Reject duplicate-email insert

- **GIVEN** a `Candidate` row exists with `email = "alice@example.com"`
- **WHEN** the application attempts a second insert with the same email
- **THEN** PostgreSQL returns a unique-violation error and the second row is not created

### Requirement: Candidate sub-records cascade by reference

`Education`, `WorkExperience`, and `Resume` rows belong to exactly one candidate via `candidateId` foreign keys.

- All three child models hold `candidateId INT NOT NULL` and a relation to `Candidate`.
- An attempt to insert a child row referencing a non-existent candidate must fail.

#### Scenario: Reject orphan child rows

- **GIVEN** no `Candidate` exists with `id = 9999`
- **WHEN** the application inserts an `Education` with `candidateId = 9999`
- **THEN** PostgreSQL returns a foreign-key violation

### Requirement: Schema lives under Prisma migration history

The schema is the union of `backend/prisma/schema.prisma` and the migrations under `backend/prisma/migrations/`. Schema changes outside this history are not supported.

- `npx prisma migrate status` from project root reports `Database schema is up to date`.
- The `_prisma_migrations` table exists in the live DB.

### Requirement: Container is reproducible from compose

The PostgreSQL instance is defined entirely by `docker-compose.yml` plus `.env`. A fresh `docker compose up -d db` from a clean checkout yields a usable empty database.

- No manual `psql` setup steps are required.
- All credentials come from `.env` — none are hard-coded in compose.
