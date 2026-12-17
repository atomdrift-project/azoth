# Sensitivity and false-positive-rate levels

Azoth exposes two ways to pick an operating point:

- **Sensitivity level (`S0`–`S9`):** gzip-style levels (`scan -0`..`-9`, API `level=0..9`) relative to this bundle's recommended default, **S5** (`FPR500`, targeting 500 false positives per 100,000,000 benign files). Each level up doubles the false-positive-rate level and each level down halves it (`default_fpr * 2^(level - 5)`, floored at 1 when positive, capped at `32,767`); use `--fpr 0` for the fitted 0.5 per 100M cut.
- **False-positive-rate level (`FPR0`–`FPR32767`; `--fpr N` / `fpr=N`):** `N` false positives per **100M benign files**, calibrated continuously up to `FPR32767` on this bundle.

## Sensitivity levels (S0–S9)

Locked test partition: 8,394,960 rows (398,598 malware, 7,996,362 benign). Higher sensitivity levels flag more files, malware and benign alike.

| Sensitivity level | CLI / API | False-positive-rate level (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| S0 | `-0` / `level=0` | `16` | 0.39% | 0.00 | 0 (0-46) | 0 |
| S1 | `-1` / `level=1` | `31` | 6.66% | 23.96 | 38 (8-110) | 3 |
| S2 | `-2` / `level=2` | `63` | 40.71% | 91.52 | 125 (60-230) | 10 |
| S3 | `-3` / `level=3` | `125` | 63.55% | 227.38 | 300 (192-447) | 24 |
| S4 | `-4` / `level=4` | `250` | 75.76% | 337.93 | 425 (294-594) | 34 |
| **S5 (default)** | `-5` / `level=5` (or omit) | `500` | 84.14% | 576.30 | 713 (540-924) | 57 |
| S6 | `-6` / `level=6` | `1,000` | 88.89% | 1,045.77 | 1,313 (1,074-1,590) | 105 |
| S7 | `-7` / `level=7` | `2,000` | 90.44% | 2,036.20 | 2,901 (2,540-3,300) | 232 |
| S8 | `-8` / `level=8` | `4,000` | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| S9 | `-9` / `level=9` | `8,000` | 91.18% | 2,482.11 | 3,789 (3,375-4,241) | 303 |

## Recall by false-positive-rate level (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `32,767` is accepted (above `FPR32767` no additional model firings occur). Each row is measured on the locked test partition at exactly that false-positive-rate level: a fixed set of round levels, the same in every release, plus wherever this bundle's sensitivity levels land (named in the Sensitivity level column). Rows with fewer than 10 test false positives are marked *few events*: their rate is mostly interval.

| False-positive-rate level | Sensitivity level | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|---|
| 0 |  | `--fpr 0` / `fpr=0` | 0.5 | 0.05% | 0.00 | 0 (0-46) | 0 (few events) |
| 1 |  | `--fpr 1` / `fpr=1` | 1 | 0.05% | 0.00 | 0 (0-46) | 0 (few events) |
| 10 |  | `--fpr 10` / `fpr=10` | 10 | 0.10% | 0.00 | 0 (0-46) | 0 (few events) |
| 16 | S0 | `--fpr 16` / `fpr=16` | 16 | 0.39% | 0.00 | 0 (0-46) | 0 (few events) |
| 25 |  | `--fpr 25` / `fpr=25` | 25 | 1.51% | 9.66 | 25 (3-90) | 2 (few events) |
| 31 | S1 | `--fpr 31` / `fpr=31` | 31 | 6.66% | 23.96 | 38 (8-110) | 3 (few events) |
| 50 |  | `--fpr 50` / `fpr=50` | 50 | 25.98% | 64.47 | 113 (51-214) | 9 (few events) |
| 63 | S2 | `--fpr 63` / `fpr=63` | 63 | 40.71% | 91.52 | 125 (60-230) | 10 |
| 100 |  | `--fpr 100` / `fpr=100` | 100 | 57.47% | 172.67 | 238 (143-371) | 19 |
| 125 | S3 | `--fpr 125` / `fpr=125` | 125 | 63.55% | 227.38 | 300 (192-447) | 24 |
| 150 |  | `--fpr 150` / `fpr=150` | 150 | 67.96% | 279.33 | 363 (243-521) | 29 |
| 200 |  | `--fpr 200` / `fpr=200` | 200 | 72.96% | 305.22 | 400 (274-565) | 32 |
| 250 | S4 | `--fpr 250` / `fpr=250` | 250 | 75.76% | 337.93 | 425 (294-594) | 34 |
| 300 |  | `--fpr 300` / `fpr=300` | 300 | 77.49% | 376.63 | 463 (326-638) | 37 |
| 400 |  | `--fpr 400` / `fpr=400` | 400 | 80.91% | 449.78 | 575 (421-767) | 46 |
| **500** | **S5** | `--fpr 500` / `fpr=500` | 500 | 84.14% | 576.30 | 713 (540-924) | 57 |
| 750 |  | `--fpr 750` / `fpr=750` | 750 | 87.00% | 755.16 | 938 (738-1,176) | 75 |
| 1,000 | S6 | `--fpr 1000` / `fpr=1000` | 1,000 | 88.89% | 1,045.77 | 1,313 (1,074-1,590) | 105 |
| 1,500 |  | `--fpr 1500` / `fpr=1500` | 1,500 | 89.66% | 1,545.30 | 1,901 (1,611-2,228) | 152 |
| 2,000 | S7 | `--fpr 2000` / `fpr=2000` | 2,000 | 90.44% | 2,036.20 | 2,901 (2,540-3,300) | 232 |
| 2,500 |  | `--fpr 2500` / `fpr=2500` | 2,500 | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 3,000 |  | `--fpr 3000` / `fpr=3000` | 3,000 | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 4,000 | S8 | `--fpr 4000` / `fpr=4000` | 4,000 | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 5,000 |  | `--fpr 5000` / `fpr=5000` | 5,000 | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 6,000 |  | `--fpr 6000` / `fpr=6000` | 6,000 | 91.17% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 7,500 |  | `--fpr 7500` / `fpr=7500` | 7,500 | 91.18% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 8,000 | S9 | `--fpr 8000` / `fpr=8000` | 8,000 | 91.18% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 10,000 |  | `--fpr 10000` / `fpr=10000` | 10,000 | 91.18% | 2,482.11 | 3,789 (3,375-4,241) | 303 |
| 15,000 |  | `--fpr 15000` / `fpr=15000` | 15,000 | 91.18% | 58,165.91 | 49,085 (47,561-50,645) | 3,925 |
| 20,000 |  | `--fpr 20000` / `fpr=20000` | 20,000 | 91.18% | 58,165.91 | 49,085 (47,561-50,645) | 3,925 |
| 25,000 |  | `--fpr 25000` / `fpr=25000` | 25,000 | 91.18% | 58,165.91 | 49,085 (47,561-50,645) | 3,925 |
| 32,767 |  | `--fpr 32767` / `fpr=32767` | 32,767 | 91.18% | 58,165.91 | 49,085 (47,561-50,645) | 3,925 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 98.0% of the benign population (dev coverage: 98.0%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** a false-positive-rate level is fit on held-out dev data. Rows marked *few events* rest on too few test false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR500 (targeting 500 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (98.0% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| False-positive-rate level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| FPR0 | 0.5 | 0.5 | 9.1 (1) | tail | 0.00 | 98.0% | 25.23 | 0 | 0 (0-46) | 0.05% |
| FPR1 | 1 | 1.0 | 9.1 (1) | tail | 0.00 | 98.0% | 50.45 | 0 | 0 (0-46) | 0.05% |
| FPR10 | 10 | 10.0 | 9.1 (1) | tail | 0.00 | 98.0% | 504.54 | 0 | 0 (0-46) | 0.10% |
| FPR25 | 25 | 25.0 | 24.9 (3) | tail | 9.66 | 98.0% | 783.56 | 2 | 25 (3-90) | 1.51% |
| FPR50 | 50 | 50.0 | 32.6 (5) | tail | 64.47 | 98.0% | already over | 9 | 113 (51-214) | 25.98% |
| FPR100 | 100 | 100.0 | 62.4 (11) | tail | 172.67 | 98.0% | already over | 19 | 238 (143-371) | 57.47% |
| FPR250 | 250 | 250.0 | 261.0 (30) | tail | 337.93 | 98.0% | already over | 34 | 425 (294-594) | 75.76% |
| FPR500 | 500 | 500.9 | 504.9 (55) | measured | 576.30 | 98.0% | already over | 57 | 713 (540-924) | 84.14% |
| FPR1000 | 1,000 | 1,035.7 | 1,043.6 (100) | measured | 1,045.77 | 98.0% | already over | 105 | 1,313 (1,074-1,590) | 88.89% |
| FPR2500 | 2,500 | 2,500.0 | 2,387.3 (232) | measured | 2,482.11 | 98.0% | 3,384.91 | 303 | 3,789 (3,375-4,241) | 91.17% |
| FPR10000 | 10,000 | 10,000.0 | 2,387.3 (232) | measured | 2,482.11 | 98.0% | 381,791.78 | 303 | 3,789 (3,375-4,241) | 91.18% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
