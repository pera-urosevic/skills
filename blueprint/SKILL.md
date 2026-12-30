---
name: blueprint
description: Analyze an existing codebase and generate an editable, high-level BLUEPRINT.md that captures domain logic, contracts, architecture, and known pain points so an agent can cleanly redevelop the app from scratch.
---

# Blueprint (Codebase → Redevelopment Spec)

## Goal

Inspect the target repository and produce a single, concise, human-editable `BLUEPRINT.md` at the repo root (or a specified output path).

**Do NOT** transcribe the codebase file-by-file or mirror its existing mess. Extract the _intent, contracts, data models, and core flows_ — separating what the app **must do** from how it is **currently implemented**.

**Writing principle — progressive disclosure:** Structure the document as a shallow tree. The top level must be skimmable in a few minutes: headings, short summaries, bold lead-ins, tables, and diagrams. Each section states the essential behavior first, then nests exact contracts, edge cases, and implementation notes underneath. A reader should be able to stop at any depth and still have a correct, self-contained picture of that level.

---

## Workflow

### 1. Recon & Boundary Mapping

Scan the repository structure without reading every line of boilerplate:

- Read project manifests (`pyproject.toml`, `package.json`, `go.mod`, `Cargo.toml`, `pubspec.yaml`, etc.), configs, and READMEs.
- Identify entry points (CLI, API routes, TUI screens, UI roots, workers).
- Identify persistence layers (SQLite schemas, migrations, local files, external APIs, env vars).
- Map major modules/packages and their actual responsibilities.

### 2. Extract Essential Behavior

Trace the primary execution paths and capture:

- **Core Capabilities / Features**: What the user or calling system can actually do, as a complete user-facing feature list.
- **Data Models & State**: Core entities, schemas, invariants, and state transitions.
- **External Contracts**: Public CLI flags/commands, HTTP/RPC endpoints, config formats, IPC, or file formats that must stay compatible (or be intentionally replaced).
- **Non-Obvious Rules**: Edge cases, validation rules, concurrency/locking constraints, caching, retries, or platform-specific behavior.

### 3. Identify Technical Debt & Cleanup Opportunities

Flag what should **not** be copied into the rewrite:

- Dead code, unused dependencies, speculative abstractions, or duplicated logic.
- Tight coupling (e.g., business logic inside UI/route handlers, global mutable state).
- Fragile error handling, missing strict typing, or performance bottlenecks.
- Over-engineered layers that can be simplified.

### 4. Write `BLUEPRINT.md`

Generate `BLUEPRINT.md` using the structure below. Keep it terse, concrete, and structured with clear markdown tables and lists so the user can easily edit, delete, or annotate sections before redevelopment.

Organize by increasing detail:

- **Skim layer:** title, section headings, one-line summaries, bold lead-ins, Mermaid diagrams, and tables.
- **Dive layer:** `###` subsections grouped by topic, containing exact schemas, edge cases, failure modes, and examples.
- Keep the numbered `##` sections as a stable navigation spine; use `###` subsections for depth, and avoid going deeper than 2–3 heading levels.
- Start every section with its most important rule or summary (1–3 sentences or bullets), then details.
- One fact, one place: reference the canonical section instead of repeating details.
- Do not mix overview and deep detail in the same flat list; split it when detail starts accumulating.

---

## Required `BLUEPRINT.md` Structure

Use the required top-level sections as-is. Inside each section, lead with the high-level contract and use subsections/tables for details so a reader can skim the top of the section and optionally descend for specifics.

```markdown
# Blueprint: <Project Name>

> **Status:** Draft — review, edit, and remove anything obsolete before handing this off for redevelopment.

## 1. Features

List and briefly explain **every** user-facing feature/capability (one bullet or table row each: name + what it does). This is the top-level skim layer for product scope.

## 2. Purpose & Scope

- **What it does:** (2–3 sentences)
- **Target environment:** (OS, runtime, deployment model, local-first vs. server, etc.)
- **Must-Keep:** (Features/behaviors that are non-negotiable)
- **Out of Scope / Drop:** (Features to leave behind in the rewrite)

## 3. Architecture Overview

- **Current stack:** (brief summary)
- **Proposed clean stack:** (keep same or note recommended simplifications)
- **High-level maps:** (mermaid component diagram, data-model/ER diagram, and any key workflow diagram that clarifies boundaries)
- **Dependency direction:** (e.g., UI/CLI → Core/Domain → Storage/Adapters)

## 4. Core Data Models & Persistence

List only canonical domain entities, schemas, and storage engines (SQLite tables, JSON files, etc.). Include key constraints and invariants.

## 5. Interfaces & Contracts

Document exact public surfaces:

- CLI commands / flags / exit codes
- API routes / request & response schemas
- UI views / screens / keybindings / navigation flow
- Configuration schema & environment variables

## 6. Key Workflows & Business Rules

Numbered step-by-step traces of the most important user or system flows, including non-obvious edge cases and failure modes.

## 7. Known Pain Points & Rewrite Guidance

- **Avoid repeating:** (specific coupling, anti-patterns, or bottlenecks found)
- **Simplify:** (layers/deps that can be collapsed or replaced with stdlib/lighter tools)
- **Strictness & verification:** (type checking, linting, tests, invariants to enforce from day one)

## 8. Suggested Redevelopment Milestones

Break the rewrite into small, independently verifiable vertical slices (e.g., `M1: Core schema + config`, `M2: Domain logic + unit tests`, `M3: Primary interface`, ...).

## 9. Open Questions for Review

Bullets of ambiguities, dead-looking features, or design trade-offs the user should decide on before coding starts.
```

---

## Examples

- [`examples/example.md`](examples/example.md) — full worked `BLUEPRINT.md` example. Read it for tone, depth, and section formatting.
- [`examples/example.pdf`](examples/example.pdf) — rendered version of the example.
