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
- Calibration corpus: 12,935,860 rows (784,865 malware, 12,150,995 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 82.82% | 0.00 | routed |
| 1 | 1.0 | 82.85% | 1416.0 | routed |
| 2 | 2.0 | 82.85% | 1416.0 | routed |
| 3 | 3.0 | 82.87% | 1416.0 | routed |
| 4 | 4.0 | 82.87% | 1416.0 | routed |
| 5 | 5.0 | 82.88% | 1416.0 | routed |
| 10 | 10.0 | 82.92% | 1416.0 | routed |
| 15 | 15.0 | 82.97% | 1416.0 | routed |
| 20 | 20.0 | 83.02% | 1432.4 | routed |
| 25 | 25.0 | 83.09% | 1432.4 | routed |
| 30 | 30.0 | 83.16% | 1432.4 | routed |
| 40 | 40.0 | 83.51% | 1448.9 | routed |
| 50 | 50.0 | 84.23% | 1465.3 | routed |
| 60 | 60.0 | 84.41% | 1498.3 | routed |
| 70 | 70.0 | 84.55% | 1514.7 | routed |
| 80 | 80.0 | 84.62% | 1514.7 | routed |
| 90 | 90.0 | 84.79% | 1531.2 | routed |
| 100 | 100.0 | 84.98% | 1531.2 | routed |
| 125 | 125.0 | 85.34% | 1547.7 | routed |
| 150 | 150.0 | 85.70% | 1580.6 | routed |
| 175 | 175.0 | 85.93% | 1613.5 | routed |
| 200 | 200.0 | 86.10% | 1662.9 | routed |
| 250 | 250.0 | 86.48% | 1794.6 | routed |
| 300 | 300.0 | 86.82% | 1877.0 | routed |
| 500 | 500.0 | 87.92% | 2305.0 | routed |
| 750 | 750.0 | 88.46% | 2963.6 | routed |
| 1000 | 1000.0 | 88.97% | 3441.1 | routed |
| 1250 | 1250.0 | 89.37% | 4149.1 | routed |
| 1500 | 1500.0 | 89.77% | 4626.5 | routed |
| 1750 | 1750.0 | 90.09% | 4955.8 | routed |
| 2000 | 2000.0 | 90.38% | 5597.9 | routed |
| 2250 | 2250.0 | 90.58% | 6059.0 | routed |
| 2500 | 2500.0 | 90.78% | 7079.8 | routed |
| 3000 | 3000.0 | 91.15% | 7837.1 | routed |
| 4000 | 4000.0 | 92.04% | 9467.1 | routed |
| 5000 | 5000.0 | 92.58% | 11097.1 | routed |
| 6000 | 6000.0 | 93.06% | 12760.0 | routed |
| 7500 | 7500.0 | 93.60% | 15246.2 | routed |
| 10000 | 10000.0 | 94.57% | 19543.4 | routed |
| 15000 | 15000.0 | 95.85% | 27808.6 | routed |
| 20000 | 20000.0 | 96.43% | 37802.6 | routed |
| 25000 | 25000.0 | 96.84% | 46413.6 | routed |
