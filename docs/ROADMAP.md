# Gavel: Roadmap

Status: Day 0 (2026-12-09): scaffolded, no experiments run yet.

## Phase 0: environment and data

| # | Milestone | Done when |
|---|-----------|-----------|
| 0.1 | Python env via `uv` | `uv sync && uv run pytest` passes |
| 0.2 | LLM API access | A judge call returns a verdict from a script, key kept out of the repo |
| 0.3 | Eval set | RewardBench 2 (or similar human-labelled set) loaded; item count and label format documented |

## Phase 1: diagnostics vs. judge error

| # | Milestone | Done when |
|---|-----------|-----------|
| 1.1 | Per-item diagnostics | Null-test failure rate, rerun variance, transitivity violations and IRT difficulty computed for every item |
| 1.2 | Predictive comparison | Each diagnostic (and combinations) scored on predicting judge error vs. human labels; best one reported, including nulls |
| 1.3 | Conformal layer | Conformal wrapper's empirical coverage compared to nominal across several levels |
| 1.4 | Master-key search | Automated mutation search run; correlation between item reliability and master-key robustness reported |
| 1.5 | Write-up | Short report with negative results stated plainly |
