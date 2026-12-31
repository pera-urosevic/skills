# Plan, Develop, Refurbish & Blueprint

Skills for planning, implementing, documenting, and cleaning up a codebase: `plan` writes one task file, `develop` executes it one checklist item at a time, `refurbish` rewrites specified code for clarity while preserving its behavior, and `blueprint` extracts a redevelopment spec from an existing project. All skills stop and ask rather than guess when something is missing.

```
plan ──▶ tasks/004-add-thing.md ──▶ confirm ──▶ develop 004 (BRIEF)
                                                      │
                                              apply (edit + verify)
                                                      │
                                              next item, or [DONE]
```

Layout:

```
skills/
├── plan/SKILL.md
├── develop/SKILL.md
├── blueprint/
│   ├── SKILL.md
│   └── examples/
│       ├── example.md
│       └── example.pdf
├── refurbish/SKILL.md
└── README.md
tasks/            ← lives next to the project code, never inside skills/
└── 004-add-square-function.md
```

## plan + develop

**Triggers:** "plan this", "break this down", "add a task", or a `PLAN.md` section; then `develop 003` (or `3`, `03`), `next task`, and `apply`.

### plan

Turns one description into **exactly one** task file at `tasks/<id>-<kebab-title>.md`, using this shape:

| Section      | Contents                                                          |
| ------------ | ----------------------------------------------------------------- |
| Description  | What to do and why                                                |
| Files        | Paths the implementer may touch                                   |
| Checklist    | 2–6 verb-first items, each with a check                           |
| Verification | One non-interactive command (or `manual`) and the expected result |
| Notes        | Constraints and things not to change                              |

It does not write code. If the request is ambiguous, too broad, or already covered by an existing task, it stops and asks.

### develop

Each cycle handles **one checklist item** in two phases:

1. **BRIEF** — read-only. Locates the task, reads the target files, and prints the exact file, edit, and verification. Nothing is changed.
2. **APPLY** — after you say `apply`, makes exactly that edit, runs the verification, and ticks `[x]` only if it passes.

Then it stops and waits. When every item is checked, the title gains `[DONE]`. Verification must be non-interactive with a clear expectation; anything visual is marked `manual` and confirmed by you. No checklist item is marked done while verification fails, and the next item is never started without your approval.

### Example

```
You: plan add a square function to mathutils.py
      → tasks/004-add-square-function.md  (one task, verify: square(3) == 9)

You: develop 004
      → Brief: item 1/2 — add square(n) to mathutils.py
        Edit: append `def square(n): return n * n`
        Verify: python3 -c "from mathutils import square; assert square(3) == 9" → exit 0

You: apply
      → Applied: mathutils.py
        Next: item 2 is unchecked. Run `develop 004` for the next brief.
```

## blueprint

**Trigger:** "blueprint this", "analyze the codebase", "write a BLUEPRINT.md".

Analyzes an existing repository and writes a single editable `BLUEPRINT.md` at the repo root. It extracts **intent and contracts** rather than transcribing code, flagging technical debt to leave behind.

The document follows a fixed 9-section structure (Features, Purpose & Scope, Architecture Overview, Data Models & Persistence, Interfaces & Contracts, Key Workflows & Business Rules, Known Pain Points & Rewrite Guidance, Suggested Redevelopment Milestones, Open Questions) built for progressive disclosure: skimmable top level, detail in subsections.

**Examples:** `blueprint/examples/` holds a worked example — [`example.md`](blueprint/examples/example.md) (a complete `BLUEPRINT.md` for a sample app) and `@blueprint/examples/example.pdf` (rendered version).

## refurbish

**Trigger:** "refurbish this", "clean up this code", "refactor", or "rewrite for maintainability".

Rewrites the specified files/folders into clean, simple, understandable, maintainable code **without changing its functionality as seen from outside** (public APIs, CLI flags, file formats, observable outputs). It never adds dependencies, features, or speculative abstractions.

Flow: ask for specific goals → read-only plan (public surface, debt, test coverage) → you confirm → one-pass refactor → verify with existing tests plus new tests for uncovered public behavior, and the project's typechecker/linter if it has them → concise report.

Full rules, templates, and stop conditions live in [`plan/SKILL.md`](plan/SKILL.md), [`develop/SKILL.md`](develop/SKILL.md), [`refurbish/SKILL.md`](refurbish/SKILL.md), and [`blueprint/SKILL.md`](blueprint/SKILL.md).
