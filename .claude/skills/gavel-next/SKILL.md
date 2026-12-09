---
name: gavel-next
description: Use when deciding what to build or run next in Gavel and you want the single highest-leverage milestone picked from the repo's own roadmap (not invented), ending with a ready-to-run handoff. Triggers on "gavel-next", "gvn", "what's next", "next experiment", "pick next".
arguments: ""
---

# Gavel Next (pick the most important milestone)

## Overview

Read the repo's own roadmap, rank the real candidate milestones, and recommend the
single highest-leverage one to run next. End with a ready-to-paste
`gavel-begin-fast` invocation.

This skill RECOMMENDS and hands off. It does NOT create a worktree itself.

## When to use

- "what should I run next", at the start of a session.
- Not for: executing a chosen milestone (use `gavel-begin-fast`), or planning an
  already-chosen one (use `prd-interview` / `tech-plan`).

## The candidate set is the FILES, never invented

- `docs/ROADMAP.md`: the Phase 0 (environment/toolchain setup) and Phase 1 (first
  experiment) milestone tables. The primary candidate set.
- `CLAUDE.md` and `VISION.md`: the research question, the guardrails, and the
  "Quick facts for grounding" section.
- `docs/planning/*/`: in-flight, completed, and deferred work, once any exists.
- `git log` / the test suite: what actually happened. **Today there are no commits
  beyond the scaffold** — say so plainly.

## How to rank

1. **Phase 0 blockers come first.** If a milestone needs a tool that isn't
   installed yet (check `scripts/check_toolchain.py` if one exists), that
   installation is the priority, not a later milestone.
2. **Respect the design-doc gate.** Nothing in Phase 1 skips straight to
   implementation without a confirmed experiment design.
3. **A result the code didn't produce is not a candidate.** Don't recommend
   "writing up the finding" before the experiment that would produce it exists.

## Process

1. Read the files above. Build the candidate list.
2. For each candidate: current state (cite the file), dependency status, what it
   would actually tell you if it ran, any known blocker.
3. Rank. Pick ONE, plus one or two alternates.
4. Sanity-check against `CLAUDE.md`'s grounding rule.
5. Produce the handoff.

## Output format

- **The pick**: one line naming the milestone (with its M-id from `docs/ROADMAP.md`) and a kebab-case slug.
- **Why**: 2 to 3 bullets.
- **Alternates.**
- **Known caveat**: nearest blocker or risk.
- **Handoff prompt**: a `gvbf experiment <slug>` line plus a 3 to 5 sentence brief.

## Honesty rules

- Ground every claim in a named file. Say "not started" rather than implying progress.
- Never recommend skipping the design-doc gate, and never present a projected result as an actual one.

## Common mistakes

| Mistake | Fix |
|---|---|
| Inventing a milestone not in `docs/ROADMAP.md` | The candidate set is that file's milestone tables |
| Recommending Phase 1 work while a Phase 0 blocker is open | Clear the blocker first |
| Starting the worktree from this skill | Only recommend; the user runs `gvbf` |
