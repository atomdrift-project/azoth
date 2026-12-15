# Sensitivity and false-positive-rate levels

Azoth exposes two ways to pick an operating point:

- **Sensitivity level (`S0`–`S9`):** gzip-style levels (`scan -0`..`-9`, API `level=0..9`) relative to this bundle's recommended default, **S5** (`FPR500`, targeting 500 false positives per 100,000,000 benign files). Each level up doubles the false-positive-rate level and each level down halves it (`default_fpr * 2^(level - 5)`, floored at 1 when positive, capped at `32,767`); use `--fpr 0` for the fitted 0.5 per 100M cut.
- **False-positive-rate level (`FPR0`–`FPR32767`; `--fpr N` / `fpr=N`):** `N` false positives per **100M benign files**, calibrated continuously up to `FPR32767` on this bundle.

## Sensitivity levels (S0–S9)

Locked test partition: 7,812,123 rows (398,251 malware, 7,413,872 benign). Higher sensitivity levels flag more files, malware and benign alike.

| Sensitivity level | CLI / API | False-positive-rate level (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| S0 | `-0` / `level=0` | `16` | 0.30% | 13.40 | 13 (0-75) | 1 |
| S1 | `-1` / `level=1` | `31` | 0.80% | 13.40 | 13 (0-75) | 1 |
| S2 | `-2` / `level=2` | `63` | 19.37% | 20.83 | 27 (3-97) | 2 |
| S3 | `-3` / `level=3` | `125` | 52.67% | 131.91 | 189 (103-317) | 14 |
| S4 | `-4` / `level=4` | `250` | 73.03% | 397.00 | 513 (363-704) | 38 |
| **S5 (default)** | `-5` / `level=5` (or omit) | `500` | 80.83% | 734.46 | 1,012 (796-1,268) | 75 |
| S6 | `-6` / `level=6` | `1,000` | 85.17% | 1,409.03 | 1,753 (1,465-2,082) | 130 |
| S7 | `-7` / `level=7` | `2,000` | 88.43% | 2,665.06 | 3,332 (2,929-3,774) | 247 |
| S8 | `-8` / `level=8` | `4,000` | 89.49% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| S9 | `-9` / `level=9` | `8,000` | 89.50% | 3,726.07 | 4,761 (4,278-5,285) | 353 |

## Recall by false-positive-rate level (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `32,767` is accepted (above `FPR32767` no additional model firings occur). Each row is measured on the locked test partition at exactly that false-positive-rate level: a fixed set of round levels, the same in every release, plus wherever this bundle's sensitivity levels land (named in the Sensitivity level column). Rows with fewer than 10 test false positives are marked *few events*: their rate is mostly interval.

| False-positive-rate level | Sensitivity level | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|---|
| 0 |  | `--fpr 0` / `fpr=0` | 0.5 | 0.02% | 0.00 | 0 (0-50) | 0 (few events) |
| 1 |  | `--fpr 1` / `fpr=1` | 1 | 0.03% | 0.00 | 0 (0-50) | 0 (few events) |
| 10 |  | `--fpr 10` / `fpr=10` | 10 | 0.19% | 0.00 | 0 (0-50) | 0 (few events) |
| 16 | S0 | `--fpr 16` / `fpr=16` | 16 | 0.30% | 13.40 | 13 (0-75) | 1 (few events) |
| 25 |  | `--fpr 25` / `fpr=25` | 25 | 0.50% | 13.40 | 13 (0-75) | 1 (few events) |
| 31 | S1 | `--fpr 31` / `fpr=31` | 31 | 0.80% | 13.40 | 13 (0-75) | 1 (few events) |
| 50 |  | `--fpr 50` / `fpr=50` | 50 | 12.18% | 20.83 | 27 (3-97) | 2 (few events) |
| 63 | S2 | `--fpr 63` / `fpr=63` | 63 | 19.37% | 20.83 | 27 (3-97) | 2 (few events) |
| 100 |  | `--fpr 100` / `fpr=100` | 100 | 42.56% | 87.76 | 94 (38-195) | 7 (few events) |
| 125 | S3 | `--fpr 125` / `fpr=125` | 125 | 52.67% | 131.91 | 189 (103-317) | 14 |
| 150 |  | `--fpr 150` / `fpr=150` | 150 | 60.14% | 151.87 | 243 (144-384) | 18 |
| 200 |  | `--fpr 200` / `fpr=200` | 200 | 68.44% | 253.30 | 378 (251-546) | 28 |
| 250 | S4 | `--fpr 250` / `fpr=250` | 250 | 73.03% | 397.00 | 513 (363-704) | 38 |
| 300 |  | `--fpr 300` / `fpr=300` | 300 | 76.00% | 438.20 | 620 (454-828) | 46 |
| 400 |  | `--fpr 400` / `fpr=400` | 400 | 79.10% | 599.92 | 890 (688-1,133) | 66 |
| **500** | **S5** | `--fpr 500` / `fpr=500` | 500 | 80.83% | 734.46 | 1,012 (796-1,268) | 75 |
| 750 |  | `--fpr 750` / `fpr=750` | 750 | 83.64% | 1,148.18 | 1,403 (1,146-1,700) | 104 |
| 1,000 | S6 | `--fpr 1000` / `fpr=1000` | 1,000 | 85.17% | 1,409.03 | 1,753 (1,465-2,082) | 130 |
| 1,500 |  | `--fpr 1500` / `fpr=1500` | 1,500 | 86.94% | 1,874.60 | 2,360 (2,024-2,737) | 175 |
| 2,000 | S7 | `--fpr 2000` / `fpr=2000` | 2,000 | 88.43% | 2,665.06 | 3,332 (2,929-3,774) | 247 |
| 2,500 |  | `--fpr 2500` / `fpr=2500` | 2,500 | 89.30% | 3,623.20 | 4,438 (3,971-4,944) | 329 |
| 3,000 |  | `--fpr 3000` / `fpr=3000` | 3,000 | 89.49% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 4,000 | S8 | `--fpr 4000` / `fpr=4000` | 4,000 | 89.49% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 5,000 |  | `--fpr 5000` / `fpr=5000` | 5,000 | 89.50% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 6,000 |  | `--fpr 6000` / `fpr=6000` | 6,000 | 89.50% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 7,500 |  | `--fpr 7500` / `fpr=7500` | 7,500 | 89.50% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 8,000 | S9 | `--fpr 8000` / `fpr=8000` | 8,000 | 89.50% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 10,000 |  | `--fpr 10000` / `fpr=10000` | 10,000 | 89.51% | 3,726.07 | 4,761 (4,278-5,285) | 353 |
| 15,000 |  | `--fpr 15000` / `fpr=15000` | 15,000 | 89.51% | 47,160.28 | 42,758 (41,282-44,273) | 3,170 |
| 20,000 |  | `--fpr 20000` / `fpr=20000` | 20,000 | 89.51% | 47,160.28 | 42,758 (41,282-44,273) | 3,170 |
| 25,000 |  | `--fpr 25000` / `fpr=25000` | 25,000 | 89.51% | 47,160.28 | 42,758 (41,282-44,273) | 3,170 |
| 32,767 |  | `--fpr 32767` / `fpr=32767` | 32,767 | 89.51% | 47,160.28 | 42,758 (41,282-44,273) | 3,170 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 97.9% of the benign population (dev coverage: 97.9%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** a false-positive-rate level is fit on held-out dev data. Rows marked *few events* rest on too few test false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR500 (targeting 500 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (97.9% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| False-positive-rate level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| FPR0 | 0.5 | 0.5 | 9.3 (1) | tail | 0.00 | 97.9% | 23.78 | 0 | 0 (0-50) | 0.02% |
| FPR1 | 1 | 1.0 | 9.3 (1) | tail | 0.00 | 97.9% | 47.56 | 0 | 0 (0-50) | 0.03% |
| FPR10 | 10 | 10.0 | 18.2 (2) | tail | 0.00 | 97.9% | 475.63 | 0 | 0 (0-50) | 0.19% |
| FPR25 | 25 | 25.0 | 18.2 (2) | tail | 13.40 | 97.9% | 565.08 | 1 | 13 (0-75) | 0.50% |
| FPR50 | 50 | 50.0 | 41.7 (4) | tail | 20.83 | 97.9% | 1,408.04 | 2 | 27 (3-97) | 12.18% |
| FPR100 | 100 | 100.0 | 55.2 (5) | tail | 87.76 | 97.9% | 670.03 | 7 | 94 (38-195) | 42.56% |
| FPR250 | 250 | 250.0 | 287.3 (23) | tail | 397.00 | 97.9% | already over | 38 | 513 (363-704) | 73.03% |
| FPR500 | 500 | 499.5 | 503.4 (42) | measured | 734.46 | 97.9% | already over | 75 | 1,012 (796-1,268) | 80.83% |
| FPR1000 | 1,000 | 1,012.2 | 1,011.3 (83) | measured | 1,409.03 | 97.9% | already over | 130 | 1,753 (1,465-2,082) | 85.17% |
| FPR2500 | 2,500 | 2,518.4 | 2,520.1 (227) | measured | 3,623.20 | 97.9% | already over | 329 | 4,438 (3,971-4,944) | 89.30% |
| FPR10000 | 10,000 | 10,000.0 | 2,674.4 (239) | measured | 3,726.07 | 97.9% | 302,135.31 | 353 | 4,761 (4,278-5,285) | 89.51% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
