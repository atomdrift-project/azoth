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
- Calibration corpus: 15,624,229 rows (797,670 malware, 14,826,559 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0.5 | 79.55% | 0.00 | routed |
| 1 | 1.0 | 79.60% | 1241.1 | routed |
| 2 | 2.0 | 79.67% | 1241.1 | routed |
| 3 | 3.0 | 79.75% | 1241.1 | routed |
| 4 | 4.0 | 79.82% | 1241.1 | routed |
| 5 | 5.0 | 79.89% | 1241.1 | routed |
| 10 | 10.0 | 80.20% | 1241.1 | routed |
| 15 | 15.0 | 80.50% | 1254.6 | routed |
| 20 | 20.0 | 81.43% | 1254.6 | routed |
| 25 | 25.0 | 82.42% | 1254.6 | routed |
| 30 | 30.0 | 83.21% | 1268.1 | routed |
| 40 | 40.0 | 84.11% | 1281.6 | routed |
| 50 | 50.0 | 84.31% | 1322.1 | routed |
| 60 | 60.0 | 84.49% | 1335.5 | routed |
| 70 | 70.0 | 84.71% | 1376.0 | routed |
| 80 | 80.0 | 84.78% | 1376.0 | routed |
| 90 | 90.0 | 84.98% | 1403.0 | routed |
| 100 | 100.0 | 85.16% | 1430.0 | routed |
| 125 | 125.0 | 85.37% | 1457.0 | routed |
| 150 | 150.0 | 85.74% | 1510.9 | routed |
| 175 | 175.0 | 86.06% | 1537.9 | routed |
| 200 | 200.0 | 86.33% | 1591.9 | routed |
| 250 | 250.0 | 86.95% | 1686.3 | routed |
| 300 | 300.0 | 87.30% | 1807.7 | routed |
| 500 | 500.0 | 88.50% | 2252.9 | routed |
| 750 | 750.0 | 89.27% | 2873.5 | routed |
| 1000 | 1000.0 | 89.76% | 3615.4 | routed |
| 1250 | 1250.0 | 90.17% | 4168.5 | routed |
| 1500 | 1500.0 | 90.50% | 4735.1 | routed |
| 1750 | 1750.0 | 90.97% | 5396.2 | routed |
| 2000 | 2000.0 | 91.24% | 5976.2 | routed |
| 2250 | 2250.0 | 91.49% | 6529.3 | routed |
| 2500 | 2500.0 | 91.72% | 7190.4 | routed |
| 3000 | 3000.0 | 92.11% | 8377.5 | routed |
| 4000 | 4000.0 | 92.82% | 10832.8 | routed |
| 5000 | 5000.0 | 93.30% | 13517.4 | routed |
| 6000 | 6000.0 | 93.78% | 15932.1 | routed |
| 7500 | 7500.0 | 94.41% | 19588.0 | routed |
| 10000 | 10000.0 | 95.23% | 26751.4 | routed |
| 15000 | 15000.0 | 96.68% | 36289.1 | routed |
| 20000 | 20000.0 | 97.28% | 46042.7 | routed |
| 25000 | 25000.0 | 97.56% | 55904.2 | routed |
