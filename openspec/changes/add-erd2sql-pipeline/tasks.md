# Tasks — add-erd2sql-pipeline

Order matters. Each task is independently committable.

## 1. Canonical prompt sources (`.ai/`)

- [x] 1.1 Create `.ai/commands/erd2sql.md` — orchestrator
- [x] 1.2 Create `.ai/agents/db-inspector.md` — Phase 1
- [x] 1.3 Create `.ai/agents/erd-to-sql.md` — Phase 2
- [x] 1.4 Create `.ai/agents/prisma-migrator.md` — Phase 3
- [x] 1.5 Create `.ai/agents/mcp-configurer.md` — Phase 4
- [x] 1.6 Create `.ai/agents/db-tester.md` — Phase 5
- [x] 1.7 Create `.ai/agents/report-writer.md` — Phase 6
- [x] 1.8 Create `.ai/skills/mermaid-erd-parsing.md`
- [x] 1.9 Create `.ai/skills/postgres-3nf-normalization.md`
- [x] 1.10 Create `.ai/skills/expand-contract-migrations.md`
- [x] 1.11 Create `.ai/skills/postgres-perf-metrics.md`
- [x] 1.12 Create `.ai/skills/mcp-postgres-setup.md`
- [x] 1.13 Create `.ai/rules/erd2sql-conventions.md`

## 2. OpenSpec scaffolding

- [x] 2.1 `openspec/project.md`
- [x] 2.2 `openspec/AGENTS.md`
- [x] 2.3 `openspec/specs/database-schema/spec.md` — current state
- [x] 2.4 `openspec/specs/erd2sql-pipeline/spec.md` — new capability target
- [x] 2.5 `openspec/changes/add-erd2sql-pipeline/proposal.md`
- [x] 2.6 `openspec/changes/add-erd2sql-pipeline/tasks.md` (this file)
- [x] 2.7 `openspec/changes/add-erd2sql-pipeline/design.md`
- [x] 2.8 `openspec/changes/add-erd2sql-pipeline/specs/erd2sql-pipeline/spec.md` — delta

## 3. IDE-portable symlink layer

- [x] 3.1 `.claude/commands/erd2sql.md` → `.ai/commands/erd2sql.md`
- [x] 3.2 `.claude/agents/*.md` → `.ai/agents/*.md` (6 links)
- [x] 3.3 `.claude/skills/*/SKILL.md` → `.ai/skills/*.md` (5 links, dir-per-skill)
- [x] 3.4 `.cursor/rules/erd2sql.mdc` → `.ai/rules/erd2sql-conventions.md`
- [x] 3.5 `.github/copilot-instructions.md` → `.ai/rules/erd2sql-conventions.md`
- [x] 3.6 `prompts/prompts-JCMM.md` → `.ai/commands/erd2sql.md`

## 4. Runtime artifacts

- [x] 4.1 `docs/report.md` — empty template with required sections
- [x] 4.2 `PR.md` — English summary of this build (project sheet, folder map, usage, change log)

## 5. Validation (post-implementation, run manually)

- [ ] 5.1 Populate `docs/db.mermaid` with a non-trivial ERD (≥ 2 new entities)
- [ ] 5.2 Run `/erd2sql docs/db.mermaid` end-to-end
- [ ] 5.3 Verify `docs/report.md` has a "Latest run" section with non-placeholder content
- [ ] 5.4 Verify the new tables exist via `docker compose exec db psql -U $DB_USER -d $DB_NAME -c '\dt'`
- [ ] 5.5 Verify Phase 5 left no rows (`SELECT count(*) FROM <new-table>` → 0)

## 6. Archive

- [ ] 6.1 After validation passes, fold the delta in `changes/add-erd2sql-pipeline/specs/erd2sql-pipeline/spec.md` into the live spec (already pre-merged in step 2.4 — verify they match)
- [ ] 6.2 `git mv openspec/changes/add-erd2sql-pipeline openspec/changes/archive/add-erd2sql-pipeline`
