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
- Calibration corpus: 16,222,759 rows (797,842 malware, 15,424,917 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 80.49% | 0.00 | routed |
| 1 | 1.0 | 80.54% | 1050.3 | routed |
| 2 | 2.0 | 80.59% | 1050.3 | routed |
| 3 | 3.0 | 80.64% | 1050.3 | routed |
| 4 | 4.0 | 80.68% | 1050.3 | routed |
| 5 | 5.0 | 80.75% | 1050.3 | routed |
| 10 | 10.0 | 81.08% | 1050.3 | routed |
| 15 | 15.0 | 81.35% | 1063.3 | routed |
| 20 | 20.0 | 81.49% | 1063.3 | routed |
| 25 | 25.0 | 81.61% | 1063.3 | routed |
| 30 | 30.0 | 81.69% | 1076.3 | routed |
| 40 | 40.0 | 81.76% | 1115.2 | routed |
| 50 | 50.0 | 81.80% | 1128.1 | routed |
| 60 | 60.0 | 81.97% | 1128.1 | routed |
| 70 | 70.0 | 82.17% | 1141.1 | routed |
| 80 | 80.0 | 82.28% | 1154.1 | routed |
| 90 | 90.0 | 82.50% | 1180.0 | routed |
| 100 | 100.0 | 83.49% | 1218.9 | routed |
| 125 | 125.0 | 84.79% | 1244.8 | routed |
| 150 | 150.0 | 85.32% | 1270.8 | routed |
| 175 | 175.0 | 85.66% | 1361.5 | routed |
| 200 | 200.0 | 85.88% | 1413.4 | routed |
| 250 | 250.0 | 86.44% | 1504.2 | routed |
| 300 | 300.0 | 87.27% | 1633.8 | routed |
| 500 | 500.0 | 88.82% | 2074.7 | routed |
| 750 | 750.0 | 90.34% | 2671.2 | routed |
| 1000 | 1000.0 | 91.30% | 3280.7 | routed |
| 1250 | 1250.0 | 92.00% | 3890.1 | routed |
| 1500 | 1500.0 | 92.63% | 4538.5 | routed |
| 1750 | 1750.0 | 93.32% | 5070.1 | routed |
| 2000 | 2000.0 | 93.72% | 5640.7 | routed |
| 2250 | 2250.0 | 94.04% | 6068.6 | routed |
| 2500 | 2500.0 | 94.29% | 6768.8 | routed |
| 3000 | 3000.0 | 94.69% | 7715.4 | routed |
| 4000 | 4000.0 | 95.39% | 9777.1 | routed |
| 5000 | 5000.0 | 95.85% | 11955.6 | routed |
| 6000 | 6000.0 | 96.26% | 14224.8 | routed |
| 7500 | 7500.0 | 96.60% | 17414.7 | routed |
| 10000 | 10000.0 | 97.03% | 23042.4 | routed |
| 15000 | 15000.0 | 97.47% | 32754.7 | routed |
| 20000 | 20000.0 | 97.74% | 42713.4 | routed |
| 25000 | 25000.0 | 97.91% | 53800.2 | routed |
