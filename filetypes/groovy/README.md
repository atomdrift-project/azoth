# `filetype/groovy`

LightGBM specialist for `groovy`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `groovy` slice of the locked test partition: 9 malware / 1,643 benign (1,652 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier |
|---:|---:|---:|---:|---:|
| 0.516457 | 0.828498 | 0.571429 | 44.44% | - |

## Specialist Performance

`filetypes/groovy` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.516457 | 0.828498 | 0.571429 | 44.44% | 0.0032 | — |

## Recall by false-positive-rate level (pool-adjusted)

<img src="recall_curve.svg" alt="groovy: recall by false-positive-rate level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted false-positive-rate level. FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR500 reported operating point.

## Routing

Files matching `groovy` are scored by `filegroups/source`, `filetypes/groovy`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 9,734 (43 mal / 9,691 ben) |
| Feature spec | 488 features (`accepted_pinned`) |
| n_estimators | 400 |
| num_leaves | 32 |
| max_depth | 8 |
| min_child_samples | 10 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 5.0 |
| early_stopping_rounds | 50 |
| device | cpu |
