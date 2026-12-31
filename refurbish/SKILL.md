---
name: refurbish
description: Rewrite/refactor specified code (files or folders) into clean, simple, understandable, maintainable code while preserving external functionality. Use when the user says "refurbish", "clean up this code", "refactor", or "rewrite for maintainability". Ask about goals first, plan, confirm, then do it in one pass and verify with tests.
---

# Refurbish

Rewrite specified code so it is clean, simple, understandable, and maintainable — **without changing its functionality as seen from outside**.

## Rules

- Work in the project working directory. Refurbish only the specified files/folders; do not touch unrelated code.
- External behavior is sacred: public APIs, CLI flags/exit codes, file formats, schemas, and observable outputs must stay identical. Internal structure may change freely.
- Do not add new dependencies, new features, or speculative abstractions. Do not "improve" beyond clarity and maintainability.
- Keep the project's existing conventions, language, test framework, and tooling.
- If anything is missing, ambiguous, or unverifiable, stop and ask. Do not guess.

## Workflow

### 1. Ask goals (before anything else)

Ask the user: **"Are there any specific goals for this refurbish?"**

Examples of goals to collect: reduce a specific file's complexity, remove duplication, simplify error handling, strengthen typing, split an oversized module. Also confirm the exact scope (which files/folders) if not already given.

Record the goals. They shape the plan in step 2. If the user has none, proceed with the default goal: clarity and maintainability with unchanged behavior.

### 2. Plan (read-only)

Survey the target code without editing anything:

- Read the manifests, configs, and README to identify the language, test framework, and any type checker/linter.
- Map the public surface: entry points, exported functions/classes, CLI/API/file contracts. This is the behavior that must be preserved.
- Note what is worth refurbishing: dead code, duplication, tangled logic, deep nesting, unclear naming, over-engineered layers, weak error handling.
- Check existing test coverage of the public surface. Identify behaviors with no tests.

Present a short plan: scope, goals being addressed, the public contracts to preserve, the test strategy (existing tests + which new tests to add), and verification commands. Ask the user to confirm. Do not edit until confirmed.

### 3. Refurbish (one pass)

Rewrite the specified code in a single pass toward the plan:

- Prefer simple, direct code: fewer layers, clearer names, smaller functions, explicit error handling.
- Preserve every observable behavior, including edge cases, error messages, and side effects.
- Delete dead code and duplication only when it is genuinely unreachable/redundant.
- Keep diffs focused: no drive-by changes outside the target files.

### 4. Verify

- Run the existing test suite. Fix any regression before reporting done.
- Add tests for uncovered public behavior identified in the plan. Tests must target functionality as seen from outside (public interfaces, not internals).
- Run the project's type checker and linter if it has them; fix issues introduced by the refactor.
- If verification fails twice, stop and ask rather than looping.

### 5. Report

Summarize concisely: what was refurbished, what behaviors were preserved (and how they were verified), what tests were added, and verification results.