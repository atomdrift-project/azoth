# Azoth General

General malware detector used for every routed decision.

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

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
- Calibration corpus: 16,790,895 rows (798,240 malware, 15,992,655 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 81.17% | 0.00 | routed |
| 1 | 1.0 | 81.23% | 1213.1 | routed |
| 2 | 2.0 | 81.25% | 1213.1 | routed |
| 3 | 3.0 | 81.26% | 1213.1 | routed |
| 4 | 4.0 | 81.28% | 1213.1 | routed |
| 5 | 5.0 | 81.29% | 1213.1 | routed |
| 10 | 10.0 | 81.37% | 1213.1 | routed |
| 15 | 15.0 | 81.44% | 1213.1 | routed |
| 20 | 20.0 | 81.52% | 1213.1 | routed |
| 25 | 25.0 | 81.60% | 1213.1 | routed |
| 30 | 30.0 | 81.70% | 1238.1 | routed |
| 40 | 40.0 | 81.85% | 1250.6 | routed |
| 50 | 50.0 | 81.91% | 1263.1 | routed |
| 60 | 60.0 | 82.01% | 1275.6 | routed |
| 70 | 70.0 | 82.33% | 1288.1 | routed |
| 80 | 80.0 | 82.83% | 1300.6 | routed |
| 90 | 90.0 | 83.26% | 1338.1 | routed |
| 100 | 100.0 | 84.03% | 1338.1 | routed |
| 125 | 125.0 | 84.81% | 1375.6 | routed |
| 150 | 150.0 | 85.27% | 1413.2 | routed |
| 175 | 175.0 | 85.65% | 1363.1 | routed |
| 200 | 200.0 | 85.94% | 1413.2 | routed |
| 250 | 250.0 | 86.44% | 1538.2 | routed |
| 300 | 300.0 | 87.04% | 1663.3 | routed |
| 500 | 500.0 | 88.76% | 2151.0 | routed |
| 750 | 750.0 | 90.39% | 2863.8 | routed |
| 1000 | 1000.0 | 91.42% | 3364.1 | routed |
| 1250 | 1250.0 | 92.20% | 3976.8 | routed |
| 1500 | 1500.0 | 92.85% | 4577.1 | routed |
| 1750 | 1750.0 | 93.33% | 5340.0 | routed |
| 2000 | 2000.0 | 93.69% | 5827.7 | routed |
| 2250 | 2250.0 | 94.13% | 6515.5 | routed |
| 2500 | 2500.0 | 94.38% | 7028.3 | routed |
| 3000 | 3000.0 | 94.79% | 7928.7 | routed |
| 4000 | 4000.0 | 95.52% | 10254.8 | routed |
| 5000 | 5000.0 | 96.05% | 12730.9 | routed |
| 6000 | 6000.0 | 96.38% | 15069.5 | routed |
| 7500 | 7500.0 | 96.66% | 17520.6 | routed |
| 10000 | 10000.0 | 97.06% | 22510.4 | routed |
| 15000 | 15000.0 | 97.53% | 33102.8 | routed |
| 20000 | 20000.0 | 97.79% | 42894.9 | routed |
| 25000 | 25000.0 | 97.94% | 53837.4 | routed |
