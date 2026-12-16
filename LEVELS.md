# Sensitivity and false-positive-rate levels

Azoth exposes two ways to pick an operating point:

- **Sensitivity level (`S0`–`S9`):** gzip-style levels (`scan -0`..`-9`, API `level=0..9`) relative to this bundle's recommended default, **S5** (`FPR500`, targeting 500 false positives per 100,000,000 benign files). Each level up doubles the false-positive-rate level and each level down halves it (`default_fpr * 2^(level - 5)`, floored at 1 when positive, capped at `32,767`); use `--fpr 0` for the fitted 0.5 per 100M cut.
- **False-positive-rate level (`FPR0`–`FPR32767`; `--fpr N` / `fpr=N`):** `N` false positives per **100M benign files**, calibrated continuously up to `FPR32767` on this bundle.

## Sensitivity levels (S0–S9)

Locked test partition: 8,111,421 rows (398,377 malware, 7,713,044 benign). Higher sensitivity levels flag more files, malware and benign alike.

| Sensitivity level | CLI / API | False-positive-rate level (per 100M) | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|
| S0 | `-0` / `level=0` | `16` | 0.04% | 10.12 | 13 (0-72) | 1 |
| S1 | `-1` / `level=1` | `31` | 0.29% | 19.00 | 26 (3-94) | 2 |
| S2 | `-2` / `level=2` | `63` | 14.81% | 48.09 | 78 (29-169) | 6 |
| S3 | `-3` / `level=3` | `125` | 48.80% | 254.30 | 272 (169-416) | 21 |
| S4 | `-4` / `level=4` | `250` | 71.82% | 579.03 | 726 (548-943) | 56 |
| **S5 (default)** | `-5` / `level=5` (or omit) | `500` | 82.16% | 1,161.20 | 1,491 (1,231-1,790) | 115 |
| S6 | `-6` / `level=6` | `1,000` | 86.59% | 1,742.28 | 2,243 (1,921-2,603) | 173 |
| S7 | `-7` / `level=7` | `2,000` | 88.62% | 3,573.70 | 4,123 (3,682-4,602) | 318 |
| S8 | `-8` / `level=8` | `4,000` | 89.72% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| S9 | `-9` / `level=9` | `8,000` | 89.73% | 4,829.13 | 5,847 (5,320-6,413) | 451 |

## Recall by false-positive-rate level (`--fpr N`)

The underlying calibration curve is continuous: any integer `--fpr` between `0` and `32,767` is accepted (above `FPR32767` no additional model firings occur). Each row is measured on the locked test partition at exactly that false-positive-rate level: a fixed set of round levels, the same in every release, plus wherever this bundle's sensitivity levels land (named in the Sensitivity level column). Rows with fewer than 10 test false positives are marked *few events*: their rate is mostly interval.

| False-positive-rate level | Sensitivity level | CLI / API | Target / 100M | Test recall | Test FP / 100M (covered pop) | Test FP / 100M (corpus mix, 95% CI) | Test FP |
|---|---|---|---|---|---|---|---|
| 0 |  | `--fpr 0` / `fpr=0` | 0.5 | 0.03% | 0.00 | 0 (0-48) | 0 (few events) |
| 1 |  | `--fpr 1` / `fpr=1` | 1 | 0.03% | 0.00 | 0 (0-48) | 0 (few events) |
| 10 |  | `--fpr 10` / `fpr=10` | 10 | 0.04% | 0.00 | 0 (0-48) | 0 (few events) |
| 16 | S0 | `--fpr 16` / `fpr=16` | 16 | 0.04% | 10.12 | 13 (0-72) | 1 (few events) |
| 25 |  | `--fpr 25` / `fpr=25` | 25 | 0.16% | 19.00 | 26 (3-94) | 2 (few events) |
| 31 | S1 | `--fpr 31` / `fpr=31` | 31 | 0.29% | 19.00 | 26 (3-94) | 2 (few events) |
| 50 |  | `--fpr 50` / `fpr=50` | 50 | 8.13% | 19.19 | 52 (14-133) | 4 (few events) |
| 63 | S2 | `--fpr 63` / `fpr=63` | 63 | 14.81% | 48.09 | 78 (29-169) | 6 (few events) |
| 100 |  | `--fpr 100` / `fpr=100` | 100 | 38.81% | 155.90 | 182 (99-305) | 14 |
| 125 | S3 | `--fpr 125` / `fpr=125` | 125 | 48.80% | 254.30 | 272 (169-416) | 21 |
| 150 |  | `--fpr 150` / `fpr=150` | 150 | 56.13% | 353.61 | 428 (295-601) | 33 |
| 200 |  | `--fpr 200` / `fpr=200` | 200 | 66.46% | 432.37 | 557 (403-751) | 43 |
| 250 | S4 | `--fpr 250` / `fpr=250` | 250 | 71.82% | 579.03 | 726 (548-943) | 56 |
| 300 |  | `--fpr 300` / `fpr=300` | 300 | 74.95% | 689.32 | 882 (685-1,118) | 68 |
| 400 |  | `--fpr 400` / `fpr=400` | 400 | 78.77% | 820.22 | 1,102 (880-1,363) | 85 |
| **500** | **S5** | `--fpr 500` / `fpr=500` | 500 | 82.16% | 1,161.20 | 1,491 (1,231-1,790) | 115 |
| 750 |  | `--fpr 750` / `fpr=750` | 750 | 85.20% | 1,565.21 | 2,023 (1,718-2,366) | 156 |
| 1,000 | S6 | `--fpr 1000` / `fpr=1000` | 1,000 | 86.59% | 1,742.28 | 2,243 (1,921-2,603) | 173 |
| 1,500 |  | `--fpr 1500` / `fpr=1500` | 1,500 | 88.26% | 2,573.70 | 3,163 (2,779-3,586) | 244 |
| 2,000 | S7 | `--fpr 2000` / `fpr=2000` | 2,000 | 88.62% | 3,573.70 | 4,123 (3,682-4,602) | 318 |
| 2,500 |  | `--fpr 2500` / `fpr=2500` | 2,500 | 89.03% | 4,038.18 | 4,680 (4,210-5,189) | 361 |
| 3,000 |  | `--fpr 3000` / `fpr=3000` | 3,000 | 89.52% | 4,707.65 | 5,640 (5,122-6,196) | 435 |
| 4,000 | S8 | `--fpr 4000` / `fpr=4000` | 4,000 | 89.72% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 5,000 |  | `--fpr 5000` / `fpr=5000` | 5,000 | 89.72% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 6,000 |  | `--fpr 6000` / `fpr=6000` | 6,000 | 89.73% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 7,500 |  | `--fpr 7500` / `fpr=7500` | 7,500 | 89.73% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 8,000 | S9 | `--fpr 8000` / `fpr=8000` | 8,000 | 89.73% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 10,000 |  | `--fpr 10000` / `fpr=10000` | 10,000 | 89.74% | 4,829.13 | 5,847 (5,320-6,413) | 451 |
| 15,000 |  | `--fpr 15000` / `fpr=15000` | 15,000 | 89.74% | 41,461.61 | 35,291 (33,977-36,642) | 2,722 |
| 20,000 |  | `--fpr 20000` / `fpr=20000` | 20,000 | 89.74% | 41,461.61 | 35,291 (33,977-36,642) | 2,722 |
| 25,000 |  | `--fpr 25000` / `fpr=25000` | 25,000 | 89.74% | 41,461.61 | 35,291 (33,977-36,642) | 2,722 |
| 32,767 |  | `--fpr 32767` / `fpr=32767` | 32,767 | 89.74% | 41,461.61 | 35,291 (33,977-36,642) | 2,722 |

## Notes

- **Model decision only:** rates measure the Azoth model's decision per file and do not include rule-based trait escalation in Scan. An archive is flagged when any member is flagged, so multi-file packages flag more often than single files.
- **Covered population vs. corpus mix:** the population-weighted test rate covers 98.1% of the benign population (dev coverage: 98.1%); the corpus-mix rate is the plain count on the locked test partition, whose file-type mix differs from the population.
- **Calibration target, not a guarantee:** a false-positive-rate level is fit on held-out dev data. Rows marked *few events* rest on too few test false positives to confirm a rate directly.
- See [README.md](README.md) for per-filetype performance and bundle layout.

## Calibration diagnostics

The recommended operating point is **FPR500 (targeting 500 false positives per 100,000,000 benign files)**. The FPR cuts are continuous: each file gets one real level from a smooth curve fitted on dev held out from the policy fit, so any level between the rows below is meaningful and neighbouring levels differ. The curve is weighted by each file type's share of the population (98.1% of it is measurable on dev; the rest is not covered by the estimate). The table gives the target, the fitted dev rate at the level's cut beside the raw held-out count it smooths, and what the locked test partition measures for the frozen decision. Rates are per file, from the model's decision alone (rule-based escalation in Scan is not included); an archive is flagged when any member is, so packages with many files are flagged more often than one file.

| False-positive-rate level | Target per 100M | Dev fit | Dev raw (events) | Basis | Test per 100M, covered types | Test coverage | Uncovered rate to reach target | Test FP | Test per 100M, corpus mix (95% interval) | Test recall |
|---|---|---|---|---|---|---|---|---|---|---|
| FPR0 | 0.5 | 0.5 | 0.0 (0) | tail | 0.00 | 98.1% | 26.08 | 0 | 0 (0-48) | 0.03% |
| FPR1 | 1 | 1.0 | 0.0 (0) | tail | 0.00 | 98.1% | 52.16 | 0 | 0 (0-48) | 0.03% |
| FPR10 | 10 | 10.0 | 9.2 (1) | tail | 0.00 | 98.1% | 521.57 | 0 | 0 (0-48) | 0.04% |
| FPR25 | 25 | 25.0 | 16.9 (2) | tail | 19.00 | 98.1% | 332.18 | 2 | 26 (3-94) | 0.16% |
| FPR50 | 50 | 50.0 | 42.3 (5) | tail | 19.19 | 98.1% | 1,626.27 | 4 | 52 (14-133) | 8.13% |
| FPR100 | 100 | 100.0 | 98.8 (12) | tail | 155.90 | 98.1% | already over | 14 | 182 (99-305) | 38.81% |
| FPR250 | 250 | 250.0 | 252.0 (28) | tail | 579.03 | 98.1% | already over | 56 | 726 (548-943) | 71.82% |
| FPR500 | 500 | 501.0 | 499.2 (56) | measured | 1,161.20 | 98.1% | already over | 115 | 1,491 (1,231-1,790) | 82.16% |
| FPR1000 | 1,000 | 998.8 | 998.3 (95) | measured | 1,742.28 | 98.1% | already over | 173 | 2,243 (1,921-2,603) | 86.59% |
| FPR2500 | 2,500 | 2,508.9 | 2,512.1 (228) | measured | 4,038.18 | 98.1% | already over | 361 | 4,680 (4,210-5,189) | 89.03% |
| FPR10000 | 10,000 | 10,000.0 | 3,145.4 (286) | measured | 4,829.13 | 98.1% | 274,526.35 | 451 | 5,847 (5,320-6,413) | 89.74% |

The weighted test rate is conditional on the population share measurable on dev and represented by benign rows at that FPR on test. The uncovered rate column shows how high that remaining share's rate (per 100,000,000 benign files) could be before the whole-population target is used up. It is a sensitivity calculation, not a claim about the missing types. The corpus-mix rate is the plain count over the test partition, whose file-type mix differs from the population's.

Basis: *measured* is the smoothed held-out dev curve; *tail* is the strict end, a generalized Pareto fit to the 40 strictest held-out events, never lighter than exponential, so it errs toward caution. The raw column is the unsmoothed held-out rate and its event count; where they differ, the raw count is the noisier of the two. Below about L10 the test partition sees too few false positives to confirm a rate. See [LEVEL_PLAN.md](https://github.com/atomdrift-project/collimator/blob/main/LEVEL_PLAN.md).
