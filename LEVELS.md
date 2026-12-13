# Levels and False-Positive Budgets

Azoth exposes two ways to pick an operating point:

- **Level (`L0`–`L9`):** relative gzip-style presets (`scan -0`..`-9`, API `level=0..9`) scaled around this bundle's recommended default, **L5** (`FPR 1,250`, targeting 1,250 false positives per 100,000,000 benign files). Each step halves or doubles the budget (`default_fpr * 2^(level - 5)`, floored at 1 when positive, capped at `32,767`); use `--fpr 0` for the fitted 0.5 per 100M cut.
- **FPR (`--fpr N` / `fpr=N`):** an exact false-positive budget (`0`–`32,767`, calibrated continuously up to `FPR 32,767` on this bundle), expressed as false positives per **100M benign files**.

## Preset levels (L0–L9)

Locked test partition: 7,350,650 rows (395,214 malware, 6,955,436 benign). Lower levels are stricter; higher levels are looser.

| Level | CLI / API | Effective FPR (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| L0 | `-0` / `level=0` | `39` | 0.56% | 28.76 | 29 (3-104) | 2 |
| L1 | `-1` / `level=1` | `78` | 14.77% | 49.93 | 43 (9-126) | 3 |
| L2 | `-2` / `level=2` | `156` | 44.71% | 132.49 | 201 (110-338) | 14 |
| L3 | `-3` / `level=3` | `313` | 65.35% | 260.76 | 417 (279-599) | 29 |
| L4 | `-4` / `level=4` | `625` | 75.01% | 511.98 | 661 (484-882) | 46 |
| **L5 (default)** | `-5` / `level=5` (or omit) | `1,250` | 84.32% | 1,286.48 | 1,538 (1,261-1,859) | 107 |
| L6 | `-6` / `level=6` | `2,500` | 89.99% | 2,175.96 | 2,645 (2,277-3,056) | 184 |
| L7 | `-7` / `level=7` | `5,000` | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| L8 | `-8` / `level=8` | `10,000` | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| L9 | `-9` / `level=9` | `20,000` | 90.91% | 46,903.45 | 39,135 (37,678-40,633) | 2,722 |

## Recall by FPR (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `32,767` is accepted (above `FPR 32,767` no additional model firings occur). Each row is measured on the locked test partition at exactly that FPR: a fixed set of round budgets, the same in every release, plus wherever this bundle's presets land (named in the Level column). Rows with fewer than 10 test false positives are marked *few events*: their rate is mostly interval.

| FPR | Level | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|---|
| 0 |  | `--fpr 0` / `fpr=0` | 0.5 | 0.09% | 0.00 | 0 (0-53) | 0 (few events) |
| 1 |  | `--fpr 1` / `fpr=1` | 1 | 0.27% | 0.00 | 0 (0-53) | 0 (few events) |
| 10 |  | `--fpr 10` / `fpr=10` | 10 | 0.50% | 0.00 | 0 (0-53) | 0 (few events) |
| 25 |  | `--fpr 25` / `fpr=25` | 25 | 0.53% | 28.76 | 29 (3-104) | 2 (few events) |
| 39 | L0 | `--fpr 39` / `fpr=39` | 39 | 0.56% | 28.76 | 29 (3-104) | 2 (few events) |
| 50 |  | `--fpr 50` / `fpr=50` | 50 | 0.63% | 28.76 | 29 (3-104) | 2 (few events) |
| 78 | L1 | `--fpr 78` / `fpr=78` | 78 | 14.77% | 49.93 | 43 (9-126) | 3 (few events) |
| 100 |  | `--fpr 100` / `fpr=100` | 100 | 26.41% | 53.82 | 58 (16-147) | 4 (few events) |
| 150 |  | `--fpr 150` / `fpr=150` | 150 | 43.31% | 116.06 | 173 (89-301) | 12 |
| 156 | L2 | `--fpr 156` / `fpr=156` | 156 | 44.71% | 132.49 | 201 (110-338) | 14 |
| 200 |  | `--fpr 200` / `fpr=200` | 200 | 53.74% | 207.71 | 273 (164-427) | 19 |
| 250 |  | `--fpr 250` / `fpr=250` | 250 | 60.52% | 234.16 | 316 (198-479) | 22 |
| 300 |  | `--fpr 300` / `fpr=300` | 300 | 64.47% | 243.96 | 388 (256-565) | 27 |
| 313 | L3 | `--fpr 313` / `fpr=313` | 313 | 65.35% | 260.76 | 417 (279-599) | 29 |
| 400 |  | `--fpr 400` / `fpr=400` | 400 | 69.65% | 294.59 | 474 (327-666) | 33 |
| 500 |  | `--fpr 500` / `fpr=500` | 500 | 72.23% | 392.66 | 561 (399-767) | 39 |
| 625 | L4 | `--fpr 625` / `fpr=625` | 625 | 75.01% | 511.98 | 661 (484-882) | 46 |
| 750 |  | `--fpr 750` / `fpr=750` | 750 | 77.22% | 714.33 | 848 (646-1,094) | 59 |
| 1,000 |  | `--fpr 1000` / `fpr=1000` | 1,000 | 80.05% | 952.66 | 1,107 (874-1,384) | 77 |
| **1,250** | **L5** | `--fpr 1250` / `fpr=1250` | 1,250 | 84.32% | 1,286.48 | 1,538 (1,261-1,859) | 107 |
| 1,500 |  | `--fpr 1500` / `fpr=1500` | 1,500 | 87.22% | 1,472.03 | 1,840 (1,535-2,188) | 128 |
| 2,000 |  | `--fpr 2000` / `fpr=2000` | 2,000 | 88.96% | 1,904.06 | 2,272 (1,931-2,655) | 158 |
| 2,500 | L6 | `--fpr 2500` / `fpr=2500` | 2,500 | 89.99% | 2,175.96 | 2,645 (2,277-3,056) | 184 |
| 3,000 |  | `--fpr 3000` / `fpr=3000` | 3,000 | 90.60% | 2,538.67 | 3,077 (2,678-3,518) | 214 |
| 4,000 |  | `--fpr 4000` / `fpr=4000` | 4,000 | 90.90% | 2,728.84 | 3,350 (2,934-3,809) | 233 |
| 5,000 | L7 | `--fpr 5000` / `fpr=5000` | 5,000 | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| 6,000 |  | `--fpr 6000` / `fpr=6000` | 6,000 | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| 7,500 |  | `--fpr 7500` / `fpr=7500` | 7,500 | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| 10,000 | L8 | `--fpr 10000` / `fpr=10000` | 10,000 | 90.91% | 2,729.20 | 3,364 (2,947-3,824) | 234 |
| 15,000 |  | `--fpr 15000` / `fpr=15000` | 15,000 | 90.91% | 46,903.45 | 39,135 (37,678-40,633) | 2,722 |
| 20,000 | L9 | `--fpr 20000` / `fpr=20000` | 20,000 | 90.91% | 46,903.45 | 39,135 (37,678-40,633) | 2,722 |
| 25,000 |  | `--fpr 25000` / `fpr=25000` | 25,000 | 90.91% | 46,903.45 | 39,135 (37,678-40,633) | 2,722 |
| 32,767 |  | `--fpr 32767` / `fpr=32767` | 32,767 | 90.91% | 46,903.45 | 39,135 (37,678-40,633) | 2,722 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 98.1% of the benign population (dev coverage: 98.1%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** an FPR budget is fit on held-out dev data. Rows marked *few events* rest on too few test false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR 1250 (targeting 1,250 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (98.1% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| Level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| L0 | 0.5 | 0.5 | 0.0 (0) | tail | 0.00 | 98.1% | 26.12 | 0 | 0 (0-53) | 0.09% |
| L1 | 1 | 1.0 | 0.0 (0) | tail | 0.00 | 98.1% | 52.24 | 0 | 0 (0-53) | 0.27% |
| L10 | 10 | 10.0 | 9.8 (1) | tail | 0.00 | 98.1% | 522.36 | 0 | 0 (0-53) | 0.50% |
| L25 | 25 | 25.0 | 40.5 (4) | tail | 28.76 | 98.1% | already over | 2 | 29 (3-104) | 0.53% |
| L50 | 50 | 50.0 | 56.8 (5) | tail | 28.76 | 98.1% | 1,138.01 | 2 | 29 (3-104) | 0.63% |
| L100 | 100 | 100.0 | 73.2 (7) | tail | 53.82 | 98.1% | 2,465.86 | 4 | 58 (16-147) | 26.41% |
| L250 | 250 | 250.0 | 220.7 (19) | tail | 234.16 | 98.1% | 1,061.34 | 22 | 316 (198-479) | 60.52% |
| L500 | 500 | 500.0 | 517.8 (41) | measured | 392.66 | 98.1% | 5,999.77 | 39 | 561 (399-767) | 72.23% |
| L1000 | 1,000 | 1,013.0 | 1,024.7 (82) | measured | 952.66 | 98.1% | 3,425.67 | 77 | 1,107 (874-1,384) | 80.05% |
| L1250 | 1,250 | 1,250.0 | 1,252.8 (103) | measured | 1,286.48 | 98.1% | already over | 107 | 1,538 (1,261-1,859) | 84.32% |
| L2500 | 2,500 | 2,497.3 | 2,494.8 (208) | measured | 2,175.96 | 98.1% | 19,102.63 | 184 | 2,645 (2,277-3,056) | 89.99% |
| L10000 | 10,000 | 10,000.0 | 3,232.1 (265) | measured | 2,729.20 | 98.1% | 382,524.76 | 234 | 3,364 (2,947-3,824) | 90.91% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
