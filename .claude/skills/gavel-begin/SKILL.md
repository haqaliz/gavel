---
name: gavel-begin
description: Use when starting work on a Gavel unit of work (an inline brief — no GitHub issues yet) and you want a short experiment-design writeup before planning. Triggers on "gavel-begin", "gvb", "gvb experiment <slug>", "begin full".
arguments: "type id"
---

# Gavel Begin (Full Track)

## Overview

Same pipeline as `gavel-begin-fast`, plus a **design-writeup phase**: a short written
case for the experiment before an approval gate, then planning.

**Invocation:** `gvb <type> <id>`.

## Pipeline

**REQUIRED SUB-SKILL:** Use `gavel-begin-fast` for the base pipeline.

Run its **Phase 0 → Phase 4 and the ⛔ design-doc review gate exactly as written.**

### Phase A — Design writeup

1. Write a short writeup in `docs/planning/{slug}/design-writeup.md`: the hypothesis,
   the experiment, the expected signal, what result would falsify the hypothesis, and
   the compute/time budget.
2. (Optional) diagram the experiment pipeline via `excalidraw` if it's non-trivial,
   saved to `docs/planning/{slug}/diagrams/*.excalidraw`.

### ⛔ Approval gate — STOP

### Final phases — Plan & implement

Run `gavel-begin-fast`'s **Phase 5** then **Phase 6**.

## Artifact layout

```
docs/planning/
├── _brief/<id>.md
├── {slug}/prd.md
├── {slug}/design-writeup.md
├── {slug}/diagrams/*.excalidraw
└── {slug}/{aspect}/plan_*.md
```

## Common mistakes

| Mistake | Fix |
|---|---|
| Writing the design writeup before the design doc (`prd.md`) is confirmed | Phase A starts only after the first gate |
| Claiming a result before the experiment actually ran | Never — report "ran and measured X", not "should show X" |
| Dropping the "re-verify before citing" caveat from `CLAUDE.md` | Always carry it into the writeup |
