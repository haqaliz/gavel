# CLAUDE.md — Gavel

## What this is
A personal research project (Day 0, 2026-12-09, no experiments run). Evaluation-methodology study of LLM-as-judge diagnostics. Not a product.

## Research question
1. Which cheap diagnostic of an LLM judge (exact-duplicate "clone" null test, self-consistency across reruns, transitivity violations, IRT item-difficulty) best predicts the judge's real accuracy on a target task?
2. Can per-item trust/reliability be predicted and calibrated without ground truth (e.g. from order-swap or replication disagreement alone), and does such a score survive adversarial "master key" inputs (a bare colon, "Thought process:")?

## Constraints
- Report negative results honestly. This is not a "defend the judge" study.
- Cheap: API calls + an eval set. No training, no GPU.
- Do not fabricate numbers or citations (see below).

## Tech direction
Plain Python via `uv`. Needs an LLM API key (not yet configured) but no training infra. Tests: `uv run pytest`.

## Structure
- `src/gavel/` — package (placeholder)
- `tests/` — pytest
- `docs/ROADMAP.md` — phases and milestones
- `VISION.md` — the bet, non-goals

## Quick facts for grounding (do not fabricate beyond these)
These claims come from search-summary-level research, not full-paper reads — re-verify before citing in anything public.
- arXiv 2606.15610 ("LLM Judges Have Dark Current"): passing an exact-clone null test does not imply a real utility threshold. 0/102 clone preferences, but strict utility lower bounds .539 and .745 missed a .75 target; aggregate success masked a weak subset (58/154 on precise instruction following).
- arXiv 2507.08794 ("One Token to Fool LLM-as-a-Judge"): master-key attacks fool reference-based judges with trivial inputs; data augmentation is the only known defense, with no guarantee.
- arXiv 2510.27106 ("Rating Roulette"): intra-rater reliability often omitted from judge evals.
- arXiv 2602.00521: IRT applied to judge evaluation.
- arXiv 2610.14029: instance-level reliability.
- arXiv 2506.09443: adversarial robustness of judges, called open.
- arXiv 2610.12083: position-bias accuracy ceiling, item-specific reliability. Test-retest can exceed 0.95 with position-bias effects above 0.10; exact-match agreement overstates reliability by 33-41 points versus Cohen's kappa.
- arXiv 2608.07813 (Master-RMs): evidence-locked non-compensatory selection.
- arXiv 2512.11150: causal evaluation with calibrated surrogates.
- arXiv 2606.19544, 2606.13685, 2609.29709: listed as related; contents not summarised here.

If you need a stat that isn't here, say it's unverified.
