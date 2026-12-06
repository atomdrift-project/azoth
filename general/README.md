# Azoth General

General malware detector used for every routed decision.

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

- Inputs: shared `feature_spec.json` (128,071 features) extracted from cleave reports.
- Feature families:
  - aggregate finding counts
  - ATT&CK/MBC n-grams
  - cleave trait taxonomy
  - element tokens
  - extended file metrics
  - format-group hints
  - hopper score
  - hostile density/escalation
  - packaged capability mode=paths
  - path/criticality bigrams/trigrams
  - repetition penalties
  - severity distribution
  - soft presence
  - structural coverage
- Technique: LightGBM binary classifier: estimators=?, num_leaves=?, max_depth=?, min_child_samples=?, learning_rate=?, subsample=?, colsample=?, reg_alpha=?, reg_lambda=?, early_stop=?, device=cpu.
- Calibration corpus: 5,026,901 rows (762,250 malware, 4,264,651 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | - | 79.85% | 0.00 | routed |
| 1 | 1.0 | 79.93% | 3565.3 | routed |
| 2 | 2.0 | 79.99% | 3565.3 | routed |
| 3 | 3.0 | 80.04% | 3565.3 | routed |
| 4 | 4.0 | 80.08% | 3565.3 | routed |
| 5 | 5.0 | 80.09% | 3565.3 | routed |
| 10 | 10.0 | 80.19% | 3565.3 | routed |
| 15 | 15.0 | 80.27% | 3565.3 | routed |
| 20 | 20.0 | 80.35% | 3565.3 | routed |
| 25 | 25.0 | 80.44% | 3565.3 | routed |
| 30 | 30.0 | 80.52% | 3565.3 | routed |
| 40 | 40.0 | 80.67% | 3565.3 | routed |
| 50 | 50.0 | 80.79% | 3565.3 | routed |
| 60 | 60.0 | 80.91% | 3565.3 | routed |
| 70 | 70.0 | 81.02% | 3565.3 | routed |
| 80 | 80.0 | 81.12% | 3565.3 | routed |
| 90 | 90.0 | 81.23% | 3565.3 | routed |
| 100 | 100.0 | 81.51% | 3612.2 | routed |
| 125 | 125.0 | 82.53% | 3612.2 | routed |
| 150 | 150.0 | 83.39% | 3659.1 | routed |
| 175 | 175.0 | 83.57% | 3659.1 | routed |
| 200 | 200.0 | 83.74% | 3706.1 | routed |
| 250 | 250.0 | 84.10% | 3753.0 | routed |
| 300 | 300.0 | 84.59% | 3846.8 | routed |
| 500 | 500.0 | 85.86% | 4128.3 | routed |
| 750 | 750.0 | 86.91% | 4456.7 | routed |
| 1000 | 1000.0 | 87.89% | 5066.5 | routed |
| 1250 | 1250.0 | 88.62% | 5348.0 | routed |
| 1500 | 1500.0 | 89.11% | 6004.8 | routed |
| 1750 | 1750.0 | 89.46% | 6520.8 | routed |
| 2000 | 2000.0 | 89.82% | 6943.0 | routed |
| 2250 | 2250.0 | 90.20% | 7599.8 | routed |
| 2500 | 2500.0 | 90.51% | 8068.9 | routed |
| 3000 | 3000.0 | 91.09% | 8913.3 | routed |
| 4000 | 4000.0 | 92.02% | 11165.1 | routed |
| 5000 | 5000.0 | 92.69% | 13370.0 | routed |
| 6000 | 6000.0 | 93.32% | 15011.9 | routed |
| 7500 | 7500.0 | 93.88% | 17779.7 | routed |
| 10000 | 10000.0 | 94.62% | 22986.9 | routed |
| 15000 | 15000.0 | 95.57% | 33636.0 | routed |
| 20000 | 20000.0 | 96.16% | 43299.9 | routed |
| 25000 | 25000.0 | 96.50% | 54042.8 | routed |
