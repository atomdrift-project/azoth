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
- Calibration corpus: 19,619,853 rows (3,027,660 malware, 16,592,193 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | - | 83.89% | 0.00 | routed |
| 1 | 1.0 | 83.95% | 5402.2 | routed |
| 2 | 2.0 | 83.95% | 5402.2 | routed |
| 3 | 3.0 | 83.96% | 5402.2 | routed |
| 4 | 4.0 | 83.96% | 5402.2 | routed |
| 5 | 5.0 | 83.97% | 5402.2 | routed |
| 10 | 10.0 | 84.00% | 5402.2 | routed |
| 15 | 15.0 | 84.05% | 5402.2 | routed |
| 20 | 20.0 | 84.07% | 5402.2 | routed |
| 25 | 25.0 | 84.09% | 5402.2 | routed |
| 30 | 30.0 | 84.12% | 5402.2 | routed |
| 40 | 40.0 | 84.16% | 5402.2 | routed |
| 50 | 50.0 | 84.20% | 5402.2 | routed |
| 60 | 60.0 | 84.24% | 5402.2 | routed |
| 70 | 70.0 | 84.29% | 5402.2 | routed |
| 80 | 80.0 | 84.34% | 5402.2 | routed |
| 90 | 90.0 | 84.39% | 5402.2 | routed |
| 100 | 100.0 | 84.44% | 5402.2 | routed |
| 125 | 125.0 | 84.57% | 5402.2 | routed |
| 150 | 150.0 | 84.68% | 5498.7 | routed |
| 175 | 175.0 | 84.76% | 5498.7 | routed |
| 200 | 200.0 | 84.87% | 5498.7 | routed |
| 250 | 250.0 | 85.31% | 5546.9 | routed |
| 300 | 300.0 | 85.92% | 5643.4 | routed |
| 500 | 500.0 | 86.69% | 6029.2 | routed |
| 750 | 750.0 | 87.63% | 6366.9 | routed |
| 1000 | 1000.0 | 88.33% | 7042.2 | routed |
| 1250 | 1250.0 | 88.81% | 7572.7 | routed |
| 1500 | 1500.0 | 89.16% | 8151.5 | routed |
| 1750 | 1750.0 | 89.56% | 8778.6 | routed |
| 2000 | 2000.0 | 90.01% | 9453.9 | routed |
| 2250 | 2250.0 | 90.34% | 9984.4 | routed |
| 2500 | 2500.0 | 90.53% | 10707.9 | routed |
| 3000 | 3000.0 | 90.93% | 12010.3 | routed |
| 4000 | 4000.0 | 91.80% | 14470.2 | routed |
| 5000 | 5000.0 | 92.32% | 16978.4 | routed |
| 6000 | 6000.0 | 92.84% | 19293.6 | routed |
| 7500 | 7500.0 | 93.44% | 22959.4 | routed |
| 10000 | 10000.0 | 94.13% | 28747.5 | routed |
| 15000 | 15000.0 | 95.10% | 42590.6 | routed |
| 20000 | 20000.0 | 95.72% | 54166.8 | routed |
| 25000 | 25000.0 | 96.23% | 66032.3 | routed |
