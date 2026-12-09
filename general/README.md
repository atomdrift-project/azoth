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
- Calibration corpus: 5,110,273 rows (772,944 malware, 4,337,329 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 70.89% | 0.00 | routed |
| 1 | 1.0 | 71.01% | 3367.3 | routed |
| 2 | 2.0 | 71.06% | 3367.3 | routed |
| 3 | 3.0 | 71.20% | 3367.3 | routed |
| 4 | 4.0 | 71.31% | 3367.3 | routed |
| 5 | 5.0 | 71.42% | 3367.3 | routed |
| 10 | 10.0 | 71.71% | 3367.3 | routed |
| 15 | 15.0 | 71.91% | 3367.3 | routed |
| 20 | 20.0 | 72.14% | 3367.3 | routed |
| 25 | 25.0 | 72.37% | 3367.3 | routed |
| 30 | 30.0 | 72.57% | 3367.3 | routed |
| 40 | 40.0 | 72.99% | 3367.3 | routed |
| 50 | 50.0 | 73.30% | 3413.4 | routed |
| 60 | 60.0 | 73.55% | 3413.4 | routed |
| 70 | 70.0 | 73.84% | 3413.4 | routed |
| 80 | 80.0 | 74.08% | 3413.4 | routed |
| 90 | 90.0 | 74.32% | 3413.4 | routed |
| 100 | 100.0 | 75.24% | 3459.6 | routed |
| 125 | 125.0 | 78.36% | 3459.6 | routed |
| 150 | 150.0 | 80.06% | 3505.7 | routed |
| 175 | 175.0 | 80.31% | 3505.7 | routed |
| 200 | 200.0 | 80.52% | 3551.8 | routed |
| 250 | 250.0 | 81.12% | 3597.9 | routed |
| 300 | 300.0 | 82.07% | 3690.2 | routed |
| 500 | 500.0 | 84.07% | 3920.8 | routed |
| 750 | 750.0 | 85.38% | 4289.9 | routed |
| 1000 | 1000.0 | 86.80% | 5027.9 | routed |
| 1250 | 1250.0 | 87.87% | 5396.9 | routed |
| 1500 | 1500.0 | 88.57% | 6042.7 | routed |
| 1750 | 1750.0 | 89.03% | 6457.8 | routed |
| 2000 | 2000.0 | 89.50% | 6873.0 | routed |
| 2250 | 2250.0 | 89.93% | 7426.5 | routed |
| 2500 | 2500.0 | 90.30% | 8072.3 | routed |
| 3000 | 3000.0 | 90.98% | 9041.0 | routed |
| 4000 | 4000.0 | 91.89% | 11255.1 | routed |
| 5000 | 5000.0 | 92.51% | 13192.5 | routed |
| 6000 | 6000.0 | 93.15% | 15083.7 | routed |
| 7500 | 7500.0 | 93.74% | 17943.6 | routed |
| 10000 | 10000.0 | 94.58% | 23109.9 | routed |
| 15000 | 15000.0 | 95.58% | 33949.8 | routed |
| 20000 | 20000.0 | 96.08% | 42990.8 | routed |
| 25000 | 25000.0 | 96.39% | 53185.0 | routed |
