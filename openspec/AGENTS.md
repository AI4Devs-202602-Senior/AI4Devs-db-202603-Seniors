# OpenSpec — agent guide

This folder follows the OpenSpec convention. Read this file before adding or editing specs.

## Rules

1. **Specs describe behaviour, not implementation.** The spec for `erd2sql-pipeline` describes WHAT the pipeline guarantees — not which subagent does which step. Implementation details live in `.ai/`.
2. **One capability per folder under `specs/`.** Folder name = capability id (kebab-case).
3. **Changes are deltas.** Never rewrite a spec in place once it is live — propose a change under `changes/<id>/` with a delta block (`## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`).
4. **Validate before merging.** A change must include `proposal.md` (why) and `tasks.md` (ordered work). `design.md` is optional but recommended for non-trivial trade-offs.
5. **Archive on landing.** When the change is shipped, fold the delta into the live spec and move the change folder under `changes/archive/`.

## Layout

```
openspec/
├── project.md                              # repo-level context
├── AGENTS.md                               # this file
├── specs/
│   ├── database-schema/
│   │   └── spec.md                         # current candidate-management capability
│   └── erd2sql-pipeline/
│       └── spec.md                         # current pipeline capability
└── changes/
    └── add-erd2sql-pipeline/
        ├── proposal.md
        ├── tasks.md
        ├── design.md
        └── specs/
            └── erd2sql-pipeline/
                └── spec.md                 # delta only
```

## How to apply a change

1. Read `proposal.md` and `tasks.md`.
2. Implement tasks in order. Tick them off in the file.
3. After the last task, fold the delta in `changes/<id>/specs/**/spec.md` into the matching live spec under `specs/`.
4. `git mv changes/<id> changes/archive/<id>` and commit.
