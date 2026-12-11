# `filetype/python_sdist`

LightGBM specialist for `python_sdist`, `pythonsdist`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `python_sdist` slice of the locked test partition: 462 malware / 2,887 benign (3,349 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1500 | Brier |
|---:|---:|---:|---:|---:|
| 0.941158 | 0.957062 | 0.901308 | 82.03% | - |

## Specialist Performance

`filetypes/python_sdist` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.972447 | 0.992715 | 0.856436 | 74.89% | 0.0146 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="python_sdist: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1500 reported operating point.

## Routing

Files matching `python_sdist` are scored by `filegroups/archives`, `filetypes/python_sdist`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 18,816 (2,712 mal / 16,104 ben) |
| Feature spec | 246618 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 1 |
| early_stopping_rounds | 25 |
| device | auto |
