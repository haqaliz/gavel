---
name: tech-plan
description: Create a phased technical implementation plan from planning artifacts in docs/planning (design doc + aspect spec). Use after prd-interview when ready to execute a specific aspect. Triggers on "tech plan", "implementation plan", "plan from PRD".
tags:
  - planning
  - documentation
metadata:
  status: trial
---

Create a phased technical implementation plan from planning artifacts under
`docs/planning/{slug}/`. This is Phase 5 of `gavel-begin-fast` — the plan it
produces is executed in Phase 6 under strict TDD.

If artifacts are in context, use them directly. Otherwise, search
`docs/planning/*/prd.md` and `docs/planning/*/*/spec.md`.

Gavel is **greenfield**: the authoritative reading is `CLAUDE.md`, `VISION.md`,
and `docs/ROADMAP.md`'s Phase 0/Phase 1 milestone tables; the code lives under
`src/gavel/` once it exists.

## Handoff Contract

- **Requirements source:** `docs/planning/{slug}/prd.md`
- **Aspect requirements source (preferred):** `docs/planning/{slug}/{aspect}/spec.md`
- **Plan output (required):** `docs/planning/{slug}/{aspect}/plan_YYYYMMDD.md`

## Deliverables

### 1. Project Setup Checklist

Directory/module structure under `src/gavel/`, `tests/`. Dependencies via `uv add`.
Note any Phase 0 toolchain dependency from `docs/ROADMAP.md` that must be satisfied
first (e.g. an external solver or compiler).

### 2. Implementation Phases

Goal, Prerequisites, Files to create/modify, Validation (`uv run pytest <path>`),
Commit message.

### 3. File-by-File Build Order

Filepath, one-line purpose, key exports, dependencies.

### 4. Testing Strategy

Unit tests mapped to phases, written first. **Start from the falsification
criterion** in the design doc — a test should be able to tell "the experiment ran
and produced X" from "it didn't run" or "it produced something else." Use small,
fast fixtures; reserve the real (possibly slow/expensive) run for an explicit
integration or script step, not the unit-test suite.

### 5. Environment & Determinism

Env vars (any API key stays in `.env`, never committed). `uv sync`. A result must
be reconstructible from the recorded script + its output alone — no "trust me, it
worked" claims.

### 6. Edge Cases & Error Handling

Name the explicit failure mode for anything that can't produce a clean result
(e.g. `TOOLCHAIN_MISSING`, `DATA_UNAVAILABLE`, `RUN_TIMED_OUT`,
`RESULT_INCONCLUSIVE`). An inconclusive run is reported as inconclusive — never
upgraded to a positive result on a guess.

### 7. Agent Execution Notes

Checkpoints for human review — flag anything that would let a claim ship without
a citation or an explicit "unverified" mark.

## Guidelines

- Be extremely explicit. Prefer small, testable increments.
- Don't plan work that lets an inferred result stand in for a measured one.
- Respect `docs/ROADMAP.md`'s Phase 0 → Phase 1 order: a Phase 1 milestone blocked
  on a Phase 0 toolchain dependency isn't plannable until that dependency is met.

## Edge Cases

- **Greenfield vs. existing codebase**: full setup for greenfield (the common case here).
- **No aspect spec exists yet**: derive candidates, ask the user to choose, draft `spec.md`.
- **Incomplete design doc**: flag it, recommend `prd-interview`.
- **Design doc with flagged gaps**: note in the plan, recommend resolution before the affected phase.
