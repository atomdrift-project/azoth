# `filetype/python`

LightGBM specialist for `python`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `python` slice of the locked test partition: 1,541 malware / 353,765 benign (355,306 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier |
|---:|---:|---:|---:|---:|
| 0.940877 | 0.999461 | 0.495136 | 33.03% | - |

## Specialist Performance

`filetypes/python` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.956704 | 0.999838 | 0.202679 | 11.29% | 0.0006 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="python: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1250 reported operating point.

## Routing

Files matching `python` are scored by `filegroups/scripts`, `filetypes/python`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 2,062,762 (10,173 mal / 2,052,589 ben) |
| Feature spec | 79846 features (`route_specific`) |
| n_estimators | 800 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
