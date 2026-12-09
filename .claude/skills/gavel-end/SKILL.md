---
name: gavel-end
description: Use when finishing local work on a Gavel unit of work and you also want a completion note in Projects Brain. Triggers on "gavel-end", "gve", "gve experiment <slug>", "end full".
arguments: "type id"
---

# Gavel End (Full Track)

## Overview

Same cleanup as `gavel-end-fast`, plus a completion note via `gavel-report`.

**Invocation:** `gve <type> <id>`.

## Pipeline

**REQUIRED SUB-SKILL:** `gavel-end-fast`. Run Phase 0 → Phase 2. Base branch `master`.

### Phase 3 — Completion note

**REQUIRED SUB-SKILL:** `gavel-report`.

| `gve` arg | `gavel-report` arg |
|---|---|
| `experiment` | `experiment` |
| `task` / `chore` | `task` |
| `writeup` | `writeup` |

## Common mistakes

| Mistake | Fix |
|---|---|
| Running the report before cleanup | Phases 0–2 first |
| Cleaning up against anything but `master` | Gavel's base branch is `master` |
