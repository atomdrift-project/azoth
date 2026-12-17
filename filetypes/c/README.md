# `filetype/c`

LightGBM specialist for `c`, `cpp`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `c` slice of the locked test partition: 1,912 malware / 319,578 benign (321,490 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier |
|---:|---:|---:|---:|---:|
| 0.971389 | 0.999684 | 0.734788 | 58.11% | - |

## Specialist Performance

`filetypes/c` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.983565 | 0.999876 | 0.751305 | 60.20% | 0.0006 | — |

## Recall by false-positive-rate level (pool-adjusted)

<img src="recall_curve.svg" alt="c: recall by false-positive-rate level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted false-positive-rate level. FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR500 reported operating point.

## Routing

Files matching `c` are scored by `filegroups/source`, `filetypes/c`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 1,929,877 (11,792 mal / 1,918,085 ben) |
| Feature spec | 9600 features (`accepted_pinned`) |
| n_estimators | 300 |
| num_leaves | 64 |
| max_depth | 10 |
| min_child_samples | 20 |
| learning_rate | 0.08 |
| subsample / colsample | 0.85 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
