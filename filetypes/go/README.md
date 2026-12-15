# `filetype/go`

LightGBM specialist for `go`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `go` slice of the locked test partition: 581 malware / 561,358 benign (561,939 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier |
|---:|---:|---:|---:|---:|
| 0.961885 | 0.997720 | 0.530973 | 36.14% | - |

## Specialist Performance

`filetypes/go` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.992820 | 0.999992 | 0.543860 | 37.35% | 0.0001 | — |

## Recall by false-positive-rate level (pool-adjusted)

<img src="recall_curve.svg" alt="go: recall by false-positive-rate level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted false-positive-rate level. FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR500 reported operating point.

## Routing

Files matching `go` are scored by `filegroups/source`, `filetypes/go`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 3,362,125 (3,432 mal / 3,358,693 ben) |
| Feature spec | 18169 features (`accepted_pinned`) |
| n_estimators | 300 |
| num_leaves | 64 |
| max_depth | 10 |
| min_child_samples | 20 |
| learning_rate | 0.08 |
| subsample / colsample | 0.85 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
