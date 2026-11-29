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
- Calibration corpus: 19,543,214 rows (3,024,141 malware, 16,519,073 benign).

| L | Nominal level | Recall | FP/100M | Threshold |
| ---: | ---: | ---: | ---: | ---: |
| 0 | - | 70.09% | 0.00 | routed |
| 1 | 1.0 | 70.13% | 5135.4 | routed |
| 2 | 2.0 | 70.15% | 5135.4 | routed |
| 3 | 3.0 | 70.17% | 5135.4 | routed |
| 4 | 4.0 | 70.18% | 5135.4 | routed |
| 5 | 5.0 | 70.20% | 5135.4 | routed |
| 10 | 10.0 | 70.31% | 5135.4 | routed |
| 15 | 15.0 | 70.40% | 5135.4 | routed |
| 20 | 20.0 | 70.49% | 5135.4 | routed |
| 25 | 25.0 | 70.59% | 5135.4 | routed |
| 30 | 30.0 | 70.69% | 5135.4 | routed |
| 40 | 40.0 | 70.86% | 5135.4 | routed |
| 50 | 50.0 | 71.03% | 5183.9 | routed |
| 60 | 60.0 | 71.20% | 5183.9 | routed |
| 70 | 70.0 | 71.39% | 5183.9 | routed |
| 80 | 80.0 | 71.61% | 5183.9 | routed |
| 90 | 90.0 | 71.78% | 5183.9 | routed |
| 100 | 100.0 | 71.91% | 5183.9 | routed |
| 125 | 125.0 | 72.12% | 5183.9 | routed |
| 150 | 150.0 | 72.44% | 5232.3 | routed |
| 175 | 175.0 | 72.92% | 5232.3 | routed |
| 200 | 200.0 | 73.36% | 5280.8 | routed |
| 250 | 250.0 | 74.12% | 5329.2 | routed |
| 300 | 300.0 | 74.94% | 5474.6 | routed |
| 500 | 500.0 | 78.42% | 5765.3 | routed |
| 750 | 750.0 | 81.42% | 6055.9 | routed |
| 1000 | 1000.0 | 83.69% | 6782.6 | routed |
| 1250 | 1250.0 | 84.85% | 7267.1 | routed |
| 1500 | 1500.0 | 86.15% | 7993.8 | routed |
| 1750 | 1750.0 | 87.07% | 8623.7 | routed |
| 2000 | 2000.0 | 87.65% | 9350.4 | routed |
| 2250 | 2250.0 | 88.10% | 9980.2 | routed |
| 2500 | 2500.0 | 88.56% | 10900.7 | routed |
| 3000 | 3000.0 | 89.27% | 12160.3 | routed |
| 4000 | 4000.0 | 90.37% | 14243.6 | routed |
| 5000 | 5000.0 | 91.30% | 16714.4 | routed |
| 6000 | 6000.0 | 92.16% | 18652.3 | routed |
| 7500 | 7500.0 | 93.08% | 22576.5 | routed |
| 10000 | 10000.0 | 94.08% | 28196.4 | routed |
| 15000 | 15000.0 | 95.15% | 41519.5 | routed |
| 20000 | 20000.0 | 95.84% | 51548.1 | routed |
| 25000 | 25000.0 | 96.36% | 64289.8 | routed |
