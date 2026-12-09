---
name: prd-generator
description: Generate, critique, and refine design docs, spec files, and roadmaps for Gavel's research work. Use to pressure-test and strengthen a design doc before planning. Triggers on "prd-generator", "prd generator".
tags:
  - documentation
  - planning
metadata:
  status: trial
---

# PRD Generator (used here for experiment-design docs)

## Philosophy

Framework-neutral. Present multiple applicable framings with tradeoffs, let the
user choose. Default to **critical feedback over validation.**

## Context

In the `gavel-begin-fast` pipeline this is Phase 4: refine and self-critique the
`prd.md` that `prd-interview` produced, then surface gaps before the review gate.

## Capabilities

| Capability | Trigger Phrases | Output |
|-----------|----------------|--------|
| **Critique design docs/specs** | "review my design doc", "what's missing" | Structured critique with severity ratings |
| **Generate design docs** | "write a design doc for" | Complete design doc |
| **Coach on framings** | "how should I scope this" | Framing comparison |
| **Review roadmaps** | "review my roadmap" | Prioritization analysis |

## Workflow 1: Critique design docs/specs

Read the full document first. Score each dimension 🔴/🟡/🟢:

1. **Hypothesis clarity**
2. **Falsification criteria**
3. **Experimental setup soundness**
4. **Scope clarity**
5. **Edge cases & risks**
6. **Grounding discipline** *(Gavel-specific)* — does every cited claim trace to
   `CLAUDE.md`'s "Quick facts for grounding" section, or is it explicitly marked
   unverified? A sourced claim with no citation, or an inferred result presented as
   a measured one, is an automatic 🔴.
7. **Feasibility signal**
8. **Reproducibility** — can the experiment be re-run from the design doc alone?

Identify the top 3 gaps. End with ONE pointed question the author probably hasn't considered.

## Workflow 2: Generate design docs

Gather inputs. Select depth (Lightweight Brief / Standard Design Doc / Full Spec).
Hypothesis & Motivation → Success/Falsification Criteria → Experimental Setup →
Requirements → Technical Considerations (name the `docs/ROADMAP.md` milestone) →
Risks & Mitigations → Out of Scope.

Always include explicit assumptions, open questions, a Risks & Mitigations section.

Self-critique with Workflow 1 against your own output.

## Workflow 3: Coach on framings

RICE, ICE, MoSCoW, Kano, Weighted Scoring, Cost of Delay/WSJF; JTBD; for research
specifically: pre-registration framing (commit to the falsification criterion
before running), power analysis (is the planned sample/run size even enough to
detect the effect).

## Workflow 4: Review roadmaps & prioritization

| Approach | Optimizes For | Tradeoff |
|----------|--------------|----------|
| **Impact-first** | Maximum signal per unit time | May defer foundational setup |
| **De-risk first** | Reduce uncertainty early (e.g. toolchain checks) | Slower visible progress |
| **Quick wins first** | Momentum | May delay the real test |
| **Dependencies-first** | Unblock parallel work | Front-loads less exciting setup |

## Visual-First Preview

```
Design doc: {slug}
├─ Hypothesis ........ {one line}
├─ Falsification ..... {one line}
├─ Setup .............. {one line}
├─ Requirements ...... must:{n}  should:{n}  nice:{n}
├─ Technical ......... {docs/ROADMAP.md milestone}
├─ Risks ............. {top risk}
└─ Out of scope ...... {one line}
```

## Anti-Patterns (Never Do These)

1. Never just validate.
2. Never prescribe a single framing.
3. Never generate a design doc without flagging its own gaps.
4. Never give generic advice.
5. Never skip the hard question.
6. **Never wave through a doc that reports a result the code hasn't produced, or
   that drops a sourced claim's "unverified" flag** — both are an automatic 🔴.
