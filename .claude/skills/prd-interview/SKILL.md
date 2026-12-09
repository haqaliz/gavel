---
name: prd-interview
description: Conduct a collaborative experiment-design interview to turn a brief into a structured design doc and aspect-level specs through guided discovery and pressure-testing. Triggers on "prd interview", "requirements interview", "prd-interview".
tags:
  - documentation
  - planning
metadata:
  status: trial
---

# PRD Interview (used here for experiment design)

Conduct a structured interview to turn a brief into a complete design doc. Challenge
assumptions. Pressure-test scope. Document what survives.

Do not create files until the Document phase.
If the tool supports a read-only or plan mode, switch to it now.

## Context

This skill is the first step in the brief-to-code pipeline (Phase 3 of
`gavel-begin-fast`). Output is a structured design doc (kept as `prd.md` for
tooling consistency with `tech-plan`) plus aspect-level specs.

**Gavel guardrail:** before documenting, sanity-check the work against
`CLAUDE.md`. Every claim either cites one of the sources listed in CLAUDE.md's
"Quick facts for grounding" section, or is marked unverified. If the design drifts
toward reporting a result the code hasn't produced yet, or toward dropping the
re-verify caveat on a sourced claim, flag it in the interview, not after.

## Discover & Challenge

Read the user's input. Read `CLAUDE.md`, `VISION.md`, and `docs/ROADMAP.md` first —
Gavel is **Day-0 research**, so these ARE the current state.

Then pressure-test. Do not soften these.

- "What happens if we don't run this?"
- "Imagine this ran and came back null. What did we actually learn?"
- "What are we choosing NOT to test if we test this?"
- For anything citing a stat: "does CLAUDE.md actually list this, or are we
  about to assert something unverified?"

Fill remaining gaps with focused questions, 2-3 at a time:

- **Hypothesis & motivation**: What exactly is being tested? Why does it matter?
- **Success**: What result would support it? What result would falsify it?
- **Scope**: Explicitly out of scope for this run?
- **Requirements**: Must/should/nice for the experiment to count as valid?
- **Technical fit**: Which milestone (from `docs/ROADMAP.md`'s Phase 0/Phase 1
  tables) does this belong to? Dependencies in place?
- **Grounding check**: Does every cited claim trace to CLAUDE.md's sources, or is
  it marked unverified?

**Stop when** the hypothesis is clear, the falsification condition is explicit,
must-haves have testable criteria, out-of-scope is explicit, and any shaky sourced
claim is flagged.

## Confirm

Summarize and confirm the slug (kebab-case, e.g. `first-pass`). Do not name the
slug `<type>-<id>`.

## Document

**Filename:** `prd.md`
**Location:** `docs/planning/{slug}/`.

```
docs/planning/{slug}/
├── prd.md
├── {aspect}/
│   ├── spec.md
│   ├── plan_YYYYMMDD.md
│   └── ...
└── ...
```

### Design-doc structure

- **Hypothesis & Motivation**, **Success/Falsification Criteria**, **Experimental
  Setup** (data, model, solver — whatever applies), **Requirements**
  (must/should/nice), **Technical Considerations** (name the milestone from
  `docs/ROADMAP.md`), **Risks & Open Questions** (including any shaky sourced
  claim), **Out of Scope**.

After writing, surface open questions. Offer to continue into aspect decomposition.

## Aspect Decomposition Mode

1. Propose aspect candidates, each with a one-line boundary.
2. Confirm aspect names (`kebab-case`).
3. Write or update `docs/planning/{slug}/{aspect}/spec.md`.

Each `spec.md`: problem slice, in-scope requirements, out-of-scope boundaries,
acceptance criteria (testable — i.e. "the script runs and produces X"), dependencies/
sequencing, open questions/risks.

## Edge Cases

- **Update existing design doc**: Read, ask what changed, update in place.
- **User says "just write it"**: Write from what you have, flag gaps, include one challenge question.
- **No brief exists**: Run full discovery from conversation.
- **Greenfield with no code to read**: Ground in `CLAUDE.md`/`VISION.md`/`docs/ROADMAP.md`; say plainly no implementation exists yet.
