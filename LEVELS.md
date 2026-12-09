# Levels and False-Positive Budgets

Azoth exposes two ways to pick an operating point:

- **Level (`L0`–`L9`):** relative gzip-style presets (`scan -0`..`-9`, API `level=0..9`) scaled around this bundle's recommended default, **L5** (`FPR 6,000`, targeting 6,000 false positives per 100,000,000 benign files). Each step moves ±20% of the default budget (`round(default_fpr * level / 5)`, floored at 1 when the default is positive); `L0` selects `FPR 0` (targeting 0.5 per 100M).
- **FPR (`--fpr N` / `fpr=N`):** an exact false-positive budget (`0`–`65,535`, calibrated continuously up to `FPR 65,535` on this bundle), expressed as false positives per **100M benign files**.

## Preset levels (L0–L9)

Locked test partition: 2,555,289 rows (385,865 malware, 2,169,424 benign). Lower levels are stricter; higher levels are looser.

| Level | CLI / API | Effective FPR (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| L0 | `-0` / `level=0` | `0` (0.5 target) | 0.00% | 0.00 | 0 (0-170) | 0 |
| L1 | `-1` / `level=1` | `1,200` | 48.24% | 154.42 | 645 (353-1,083) | 14 |
| L2 | `-2` / `level=2` | `2,400` | 68.18% | 1,988.35 | 1,936 (1,395-2,617) | 42 |
| L3 | `-3` / `level=3` | `3,600` | 72.80% | 3,254.72 | 2,720 (2,070-3,508) | 59 |
| L4 | `-4` / `level=4` | `4,800` | 75.13% | 3,573.01 | 3,181 (2,475-4,025) | 69 |
| **L5 (default)** | `-5` / `level=5` (or omit) | `6,000` | 79.89% | 4,451.15 | 4,610 (3,750-5,606) | 100 |
| L6 | `-6` / `level=6` | `7,200` | 81.49% | 5,043.04 | 5,301 (4,376-6,363) | 115 |
| L7 | `-7` / `level=7` | `8,400` | 82.98% | 7,024.58 | 8,159 (7,001-9,453) | 177 |
| L8 | `-8` / `level=8` | `9,600` | 84.13% | 7,936.64 | 16,548 (14,880-18,352) | 359 |
| L9 | `-9` / `level=9` | `10,800` | 85.04% | 9,366.26 | 22,909 (20,939-25,015) | 497 |

## Exact FPR reference (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `65,535` is accepted (above `FPR 65,535` no additional model firings occur). Use the table below to choose an approximate per-100M budget directly.

| FPR | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| 0 | `--fpr 0` / `fpr=0` | 0.5 | 0.00% | 0.00 | 0 (0-170) | 0 |
| 1 | `--fpr 1` / `fpr=1` | 1 | 0.00% | 0.00 | 0 (0-170) | 0 |
| 10 | `--fpr 10` / `fpr=10` | 10 | 0.00% | 7.82 | 46 (1-257) | 1 |
| 25 | `--fpr 25` / `fpr=25` | 25 | 0.02% | 7.82 | 46 (1-257) | 1 |
| 50 | `--fpr 50` / `fpr=50` | 50 | 0.30% | 7.82 | 46 (1-257) | 1 |
| 100 | `--fpr 100` / `fpr=100` | 100 | 5.26% | 7.82 | 92 (11-333) | 2 |
| 250 | `--fpr 250` / `fpr=250` | 250 | 16.38% | 7.82 | 138 (29-404) | 3 |
| 500 | `--fpr 500` / `fpr=500` | 500 | 24.63% | 78.65 | 277 (101-602) | 6 |
| 1,000 | `--fpr 1000` / `fpr=1000` | 1,000 | 42.42% | 120.73 | 461 (221-848) | 10 |
| 2,500 | `--fpr 2500` / `fpr=2500` | 2,500 | 68.22% | 1,988.35 | 1,936 (1,395-2,617) | 42 |
| **6,000 (L5 default)** | `--fpr 6000` / `fpr=6000` | 6,000 | 79.89% | 4,451.15 | 4,610 (3,750-5,606) | 100 |
| 10,000 | `--fpr 10000` / `fpr=10000` | 10,000 | 84.48% | 8,470.98 | 22,218 (20,278-24,293) | 482 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 97.4% of the benign population (dev coverage: 97.4%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** an FPR budget is fit on held-out dev data. Below about FPR 10 the locked test partition sees too few false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR 6000 (targeting 6,000 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (97.4% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| Level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| L0 | 0.5 | 0.5 | 0.0 (0) | tail | 0.00 | 97.4% | 18.99 | 0 | 0 (0-170) | 0.00% |
| L1 | 1 | 1.0 | 0.0 (0) | tail | 0.00 | 97.4% | 37.98 | 0 | 0 (0-170) | 0.00% |
| L10 | 10 | 10.0 | 0.0 (0) | tail | 7.82 | 97.4% | 90.45 | 1 | 46 (1-257) | 0.00% |
| L25 | 25 | 25.0 | 0.0 (0) | tail | 7.82 | 97.4% | 660.18 | 1 | 46 (1-257) | 0.02% |
| L50 | 50 | 50.0 | 30.3 (1) | tail | 7.82 | 97.4% | 1,609.72 | 1 | 46 (1-257) | 0.30% |
| L100 | 100 | 100.0 | 30.3 (1) | tail | 7.82 | 97.4% | 3,508.81 | 2 | 92 (11-333) | 5.26% |
| L250 | 250 | 250.0 | 186.2 (2) | tail | 7.82 | 97.4% | 9,206.09 | 3 | 138 (29-404) | 16.38% |
| L500 | 500 | 500.0 | 552.1 (7) | tail | 78.65 | 97.4% | 16,082.46 | 6 | 277 (101-602) | 24.63% |
| L1000 | 1,000 | 1,000.0 | 1,188.6 (15) | tail | 120.73 | 97.4% | 33,516.84 | 10 | 461 (221-848) | 42.42% |
| L2500 | 2,500 | 2,540.3 | 2,581.7 (47) | measured | 1,988.35 | 97.4% | 21,421.77 | 42 | 1,936 (1,395-2,617) | 68.22% |
| L6000 | 6,000 | 6,045.3 | 6,073.0 (121) | measured | 4,451.15 | 97.4% | 63,279.42 | 100 | 4,610 (3,750-5,606) | 79.89% |
| L10000 | 10,000 | 9,998.6 | 10,056.8 (211) | measured | 8,470.98 | 97.4% | 66,546.06 | 482 | 22,218 (20,278-24,293) | 84.48% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
