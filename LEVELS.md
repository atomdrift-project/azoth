# Levels and False-Positive Budgets

Azoth exposes two ways to pick an operating point:

- **Level (`L0`–`L9`):** relative gzip-style presets (`scan -0`..`-9`, API `level=0..9`) scaled around this bundle's recommended default, **L5** (`FPR 1,500`, targeting 1,500 false positives per 100,000,000 benign files). Each step halves or doubles the budget (`default_fpr * 2^(level - 5)`, floored at 1 when positive, capped at `32,767`); use `--fpr 0` for the fitted 0.5 per 100M cut.
- **FPR (`--fpr N` / `fpr=N`):** an exact false-positive budget (`0`–`32,767`, calibrated continuously up to `FPR 32,767` on this bundle), expressed as false positives per **100M benign files**.

## Preset levels (L0–L9)

Locked test partition: 6,469,101 rows (391,762 malware, 6,077,339 benign). Lower levels are stricter; higher levels are looser.

| Level | CLI / API | Effective FPR (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| L0 | `-0` / `level=0` | `47` | 26.91% | 32.01 | 33 (4-119) | 2 |
| L1 | `-1` / `level=1` | `94` | 46.73% | 59.78 | 99 (36-215) | 6 |
| L2 | `-2` / `level=2` | `188` | 63.93% | 234.99 | 313 (188-488) | 19 |
| L3 | `-3` / `level=3` | `375` | 75.61% | 602.90 | 708 (512-953) | 43 |
| L4 | `-4` / `level=4` | `750` | 81.34% | 941.02 | 1,152 (898-1,455) | 70 |
| **L5 (default)** | `-5` / `level=5` (or omit) | `1,500` | 84.17% | 1,506.24 | 1,876 (1,547-2,253) | 114 |
| L6 | `-6` / `level=6` | `3,000` | 86.20% | 2,846.60 | 3,406 (2,958-3,903) | 207 |
| L7 | `-7` / `level=7` | `6,000` | 88.60% | 6,733.22 | 9,873 (9,098-10,695) | 600 |
| L8 | `-8` / `level=8` | `12,000` | 90.44% | 12,158.20 | 34,884 (33,414-36,401) | 2,120 |
| L9 | `-9` / `level=9` | `24,000` | 90.86% | 23,901.75 | 58,940 (57,026-60,903) | 3,582 |

## Recall by FPR (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `32,767` is accepted (above `FPR 32,767` no additional model firings occur). Each row is measured on the locked test partition at exactly that FPR: a fixed set of round budgets, the same in every release, plus wherever this bundle's presets land (named in the Level column). Rows with fewer than 10 test false positives are marked *few events*: their rate is mostly interval.

| FPR | Level | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|---|
| 0 |  | `--fpr 0` / `fpr=0` | 0.5 | 0.00% | 0.00 | 0 (0-61) | 0 (few events) |
| 1 |  | `--fpr 1` / `fpr=1` | 1 | 0.00% | 0.00 | 0 (0-61) | 0 (few events) |
| 10 |  | `--fpr 10` / `fpr=10` | 10 | 0.06% | 0.00 | 0 (0-61) | 0 (few events) |
| 25 |  | `--fpr 25` / `fpr=25` | 25 | 13.62% | 0.00 | 0 (0-61) | 0 (few events) |
| 47 | L0 | `--fpr 47` / `fpr=47` | 47 | 26.91% | 32.01 | 33 (4-119) | 2 (few events) |
| 50 |  | `--fpr 50` / `fpr=50` | 50 | 28.70% | 32.01 | 33 (4-119) | 2 (few events) |
| 94 | L1 | `--fpr 94` / `fpr=94` | 94 | 46.73% | 59.78 | 99 (36-215) | 6 (few events) |
| 100 |  | `--fpr 100` / `fpr=100` | 100 | 48.47% | 59.78 | 99 (36-215) | 6 (few events) |
| 150 |  | `--fpr 150` / `fpr=150` | 150 | 58.94% | 184.12 | 230 (126-387) | 14 |
| 188 | L2 | `--fpr 188` / `fpr=188` | 188 | 63.93% | 234.99 | 313 (188-488) | 19 |
| 200 |  | `--fpr 200` / `fpr=200` | 200 | 65.14% | 252.73 | 346 (214-528) | 21 |
| 250 |  | `--fpr 250` / `fpr=250` | 250 | 69.26% | 427.60 | 477 (320-685) | 29 |
| 300 |  | `--fpr 300` / `fpr=300` | 300 | 72.52% | 519.34 | 609 (429-839) | 37 |
| 375 | L3 | `--fpr 375` / `fpr=375` | 375 | 75.61% | 602.90 | 708 (512-953) | 43 |
| 400 |  | `--fpr 400` / `fpr=400` | 400 | 76.35% | 602.90 | 724 (526-972) | 44 |
| 500 |  | `--fpr 500` / `fpr=500` | 500 | 78.60% | 738.54 | 856 (639-1,122) | 52 |
| 750 | L4 | `--fpr 750` / `fpr=750` | 750 | 81.34% | 941.02 | 1,152 (898-1,455) | 70 |
| 1,000 |  | `--fpr 1000` / `fpr=1000` | 1,000 | 82.94% | 1,148.23 | 1,382 (1,102-1,711) | 84 |
| **1,500** | **L5** | `--fpr 1500` / `fpr=1500` | 1,500 | 84.17% | 1,506.24 | 1,876 (1,547-2,253) | 114 |
| 2,000 |  | `--fpr 2000` / `fpr=2000` | 2,000 | 84.78% | 1,852.07 | 2,337 (1,968-2,754) | 142 |
| 2,500 |  | `--fpr 2500` / `fpr=2500` | 2,500 | 85.58% | 2,278.97 | 2,715 (2,317-3,162) | 165 |
| 3,000 | L6 | `--fpr 3000` / `fpr=3000` | 3,000 | 86.20% | 2,846.60 | 3,406 (2,958-3,903) | 207 |
| 4,000 |  | `--fpr 4000` / `fpr=4000` | 4,000 | 87.21% | 4,255.95 | 5,068 (4,518-5,667) | 308 |
| 5,000 |  | `--fpr 5000` / `fpr=5000` | 5,000 | 88.10% | 5,947.61 | 8,918 (8,183-9,702) | 542 |
| 6,000 | L7 | `--fpr 6000` / `fpr=6000` | 6,000 | 88.60% | 6,733.22 | 9,873 (9,098-10,695) | 600 |
| 7,500 |  | `--fpr 7500` / `fpr=7500` | 7,500 | 89.37% | 8,801.48 | 19,597 (18,500-20,743) | 1,191 |
| 10,000 |  | `--fpr 10000` / `fpr=10000` | 10,000 | 90.23% | 11,285.57 | 29,898 (28,539-31,305) | 1,817 |
| 12,000 | L8 | `--fpr 12000` / `fpr=12000` | 12,000 | 90.44% | 12,158.20 | 34,884 (33,414-36,401) | 2,120 |
| 15,000 |  | `--fpr 15000` / `fpr=15000` | 15,000 | 90.65% | 14,021.07 | 42,914 (41,282-44,593) | 2,608 |
| 20,000 |  | `--fpr 20000` / `fpr=20000` | 20,000 | 90.84% | 18,879.84 | 50,367 (48,599-52,184) | 3,061 |
| 24,000 | L9 | `--fpr 24000` / `fpr=24000` | 24,000 | 90.86% | 23,901.75 | 58,940 (57,026-60,903) | 3,582 |
| 25,000 |  | `--fpr 25000` / `fpr=25000` | 25,000 | 90.86% | 30,025.15 | 69,553 (67,472-71,682) | 4,227 |
| 32,767 |  | `--fpr 32767` / `fpr=32767` | 32,767 | 91.04% | 36,903.32 | 80,989 (78,742-83,284) | 4,922 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 98.0% of the benign population (dev coverage: 98.0%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** an FPR budget is fit on held-out dev data. Rows marked *few events* rest on too few test false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR 1500 (targeting 1,500 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (98.0% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| Level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| L0 | 0.5 | 0.5 | 0.0 (0) | tail | 0.00 | 98.0% | 24.67 | 0 | 0 (0-61) | 0.00% |
| L1 | 1 | 1.0 | 0.0 (0) | tail | 0.00 | 98.0% | 49.34 | 0 | 0 (0-61) | 0.00% |
| L10 | 10 | 10.0 | 18.5 (1) | tail | 0.00 | 98.0% | 493.40 | 0 | 0 (0-61) | 0.06% |
| L25 | 25 | 25.0 | 18.5 (1) | tail | 0.00 | 98.0% | 1,233.49 | 0 | 0 (0-61) | 13.62% |
| L50 | 50 | 50.0 | 44.2 (2) | tail | 32.01 | 98.0% | 919.56 | 2 | 33 (4-119) | 28.70% |
| L100 | 100 | 100.0 | 170.6 (7) | tail | 59.78 | 98.0% | 2,044.42 | 6 | 99 (36-215) | 48.47% |
| L250 | 250 | 250.0 | 251.4 (14) | tail | 427.60 | 98.0% | already over | 29 | 477 (320-685) | 69.26% |
| L500 | 500 | 500.0 | 528.6 (29) | tail | 738.54 | 98.0% | already over | 52 | 856 (639-1,122) | 78.60% |
| L1000 | 1,000 | 996.9 | 980.8 (55) | measured | 1,148.23 | 98.0% | already over | 84 | 1,382 (1,102-1,711) | 82.94% |
| L1500 | 1,500 | 1,494.1 | 1,491.5 (87) | measured | 1,506.24 | 98.0% | 1,198.25 | 114 | 1,876 (1,547-2,253) | 84.17% |
| L2500 | 2,500 | 2,527.3 | 2,526.9 (146) | measured | 2,278.97 | 98.0% | 13,184.63 | 165 | 2,715 (2,317-3,162) | 85.58% |
| L10000 | 10,000 | 9,946.1 | 9,939.0 (610) | measured | 11,285.57 | 98.0% | already over | 1,817 | 29,898 (28,539-31,305) | 90.23% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
