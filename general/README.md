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
- Calibration corpus: 14,700,184 rows (791,610 malware, 13,908,574 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 73.48% | 0.00 | routed |
| 1 | 1.0 | 73.63% | 1193.7 | routed |
| 2 | 2.0 | 73.70% | 1193.7 | routed |
| 3 | 3.0 | 73.77% | 1193.7 | routed |
| 4 | 4.0 | 73.84% | 1193.7 | routed |
| 5 | 5.0 | 73.93% | 1193.7 | routed |
| 10 | 10.0 | 74.36% | 1193.7 | routed |
| 15 | 15.0 | 74.80% | 1193.7 | routed |
| 20 | 20.0 | 75.27% | 1208.1 | routed |
| 25 | 25.0 | 75.70% | 1208.1 | routed |
| 30 | 30.0 | 76.16% | 1222.5 | routed |
| 40 | 40.0 | 77.30% | 1222.5 | routed |
| 50 | 50.0 | 78.69% | 1236.9 | routed |
| 60 | 60.0 | 80.10% | 1251.2 | routed |
| 70 | 70.0 | 80.56% | 1265.6 | routed |
| 80 | 80.0 | 81.89% | 1280.0 | routed |
| 90 | 90.0 | 82.97% | 1308.8 | routed |
| 100 | 100.0 | 83.61% | 1308.8 | routed |
| 125 | 125.0 | 84.08% | 1337.5 | routed |
| 150 | 150.0 | 84.56% | 1423.8 | routed |
| 175 | 175.0 | 84.97% | 1438.2 | routed |
| 200 | 200.0 | 85.22% | 1495.7 | routed |
| 250 | 250.0 | 85.75% | 1610.8 | routed |
| 300 | 300.0 | 86.21% | 1740.2 | routed |
| 500 | 500.0 | 87.50% | 2243.6 | routed |
| 750 | 750.0 | 88.54% | 2833.3 | routed |
| 1000 | 1000.0 | 89.33% | 3379.8 | routed |
| 1250 | 1250.0 | 90.04% | 4113.3 | routed |
| 1500 | 1500.0 | 90.65% | 4746.1 | routed |
| 1750 | 1750.0 | 91.08% | 5407.6 | routed |
| 2000 | 2000.0 | 91.39% | 5939.8 | routed |
| 2250 | 2250.0 | 91.62% | 6414.4 | routed |
| 2500 | 2500.0 | 91.86% | 7075.9 | routed |
| 3000 | 3000.0 | 92.19% | 8140.2 | routed |
| 4000 | 4000.0 | 92.78% | 10786.5 | routed |
| 5000 | 5000.0 | 93.17% | 13432.8 | routed |
| 6000 | 6000.0 | 93.68% | 15935.3 | routed |
| 7500 | 7500.0 | 94.23% | 19502.0 | routed |
| 10000 | 10000.0 | 94.95% | 25729.4 | routed |
| 15000 | 15000.0 | 96.18% | 36731.6 | routed |
| 20000 | 20000.0 | 96.79% | 45260.1 | routed |
| 25000 | 25000.0 | 97.17% | 54737.9 | routed |
