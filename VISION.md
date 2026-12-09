# Vision

**The bet:** a cheap, ground-truth-free reliability score for LLM judges can predict real judge error and survive adversarial inputs. Or it cannot, and we show exactly where it breaks.

## Why now

- Passing an exact-clone null test does not imply passing a utility threshold. Judges had 0/102 clone preferences yet missed a .75 target, and aggregate success hid weak subsets (arXiv 2606.15610).
- Judges are fooled by trivial inputs such as a bare colon or "Thought process:", and the only known defense (data augmentation) has no guarantee (arXiv 2507.08794, 2506.09443).
- Intra-rater reliability is often omitted from judge evals (arXiv 2510.27106).
- Reliability and validity decouple: test-retest can exceed 0.95 alongside position-bias effects above 0.10.
- Null tests, IRT, conformal prediction, transitivity checks and instance-level reliability have never been compared head-to-head in one study.

(Search-summary-level claims; re-verify before citing publicly.)

## Why it is tractable

API calls plus one human-labelled eval set. No training, no GPU.

## Non-goals

- Not a "defend the judge" project or a new judge.
- No training infrastructure.
- No claims beyond what the experiments show.

## Mantra

Measure the ruler before trusting the measurement.
