# `filetype/json`

LightGBM specialist for `json`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `json` slice of the locked test partition: 148 malware / 133,188 benign (133,336 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier |
|---:|---:|---:|---:|---:|
| 0.991120 | 0.999862 | 0.935714 | 88.51% | - |

## Specialist Performance

`filetypes/json` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.991285 | 0.999971 | 0.939502 | 89.19% | 0.0001 | — |

## Recall by false-positive-rate level (pool-adjusted)

<img src="recall_curve.svg" alt="json: recall by false-positive-rate level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted false-positive-rate level. FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR500 reported operating point.

## Routing

Files matching `json` are scored by `filegroups/config`, `filetypes/json`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 799,314 (1,501 mal / 797,813 ben) |
| Feature spec | 3525 features (`route_specific`) |
| n_estimators | 320 |
| num_leaves | 128 |
| max_depth | 12 |
| min_child_samples | 150 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 2.0 |
| early_stopping_rounds | 25 |
| device | cpu |
