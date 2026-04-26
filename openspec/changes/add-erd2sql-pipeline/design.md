# Design — add-erd2sql-pipeline

## Decisions

### D1. Why subagents instead of one big prompt

The pipeline has 7 distinct phases, three of which (`erd-to-sql`, `mcp-configurer`, parts of `db-tester`) operate on disjoint inputs. Splitting them lets the orchestrator parallelize Phase 4 with Phase 2, replay Phase 5 with feedback without re-running Phase 1, and keep each subagent's context window focused on its own tools. It also lets a human reuse `db-inspector` standalone for unrelated tasks.

### D2. Why OpenSpec over Spec Kit / BMAD

OpenSpec's delta model (`## ADDED Requirements` / `## MODIFIED Requirements` / `## REMOVED Requirements`) maps cleanly onto Expand-Contract — you can describe a planned Contract step as a future change without retroactively editing the live spec. Spec Kit is heavier and assumes a slash-command-driven scaffolding flow that overlaps with what we already have in `.claude/commands/`. BMAD is overkill for a pipeline of this size.

### D3. Why a feedback loop with a hard cap of 2

The Phase 5 → Phase 2 loop catches missing-index and obvious-redundancy cases that a static ERD-to-SQL converter cannot. But chasing perf to convergence can spiral — the planner is non-deterministic on cold caches, and a recommendation in iteration N can be invalidated by iteration N+1's data. Two iterations is enough to land the obvious wins; further tuning belongs in a human-driven follow-up.

### D4. Why symlinks for IDE portability

Each IDE has its own expected directory (`.claude/`, `.cursor/`, `.github/copilot-instructions.md`). Duplicating prompt content across them invites drift the moment one is edited. A canonical `.ai/` directory with symlinks gives single-source-of-truth without forcing IDE-specific tooling. Where the IDE expects a different file extension (Cursor's `.mdc`), the symlink uses the IDE's name and the OS resolves the content; the canonical file's frontmatter is a superset of what every IDE consumes.

### D5. Why MCP for Phase 5 specifically

`db-tester` could run `psql` directly, and in fact does for the multi-statement transaction (MCP servers typically open a session per call, breaking the transaction). The MCP server still exists for **interactive** follow-ups by the user — once the pipeline finishes, the user can ask the agent host "show me the slowest query against the new schema" and it talks to `lti-postgres` without bespoke wiring.

### D6. Why store the orchestrator at `prompts/prompts-JCMM.md` as a symlink

The brief (`master_prompt.md` step 7) requires the prompt at that path. Making it a symlink to the canonical `.ai/commands/erd2sql.md` means the user can `cat prompts/prompts-JCMM.md` to get the runnable orchestrator AND any future edit to the canonical file is reflected without a copy-paste step.

## Trade-offs accepted

- **Cursor `.mdc` vs `.md`:** Cursor expects `.mdc`; we symlink `.cursor/rules/erd2sql.mdc` → the `.md` canonical. Cursor reads the contents fine; the extension mismatch is cosmetic.
- **No automatic Contract phase:** A future `/erd2sql` invocation can run a Contract migration, but it is human-triggered. Auto-Contracting on ERD removal would silently drop columns that the running app might still write to.
- **Phase 5 uses `psql`, not MCP, for the perf transaction:** MCP servers usually pool/reset connections per call, breaking `BEGIN`/`ROLLBACK`. The trade is one extra dependency (`psql` inside the container) for a guaranteed single-session transaction.
