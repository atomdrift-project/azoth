# `filetype/dos_com`

LightGBM specialist for `dos_com`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `dos_com` slice of the locked test partition: 1,258 malware / 53 benign (1,311 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier |
|---:|---:|---:|---:|---:|
| 0.997622 | 0.946516 | 0.842299 | 72.81% | - |

## Specialist Performance

`filetypes/dos_com` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.998299 | 0.960907 | 0.821546 | 69.71% | 0.2356 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="dos_com: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1250 reported operating point.

## Routing

Files matching `dos_com` are scored by `filegroups/machine_code`, `filetypes/dos_com`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 5,470 (5,169 mal / 301 ben) |
| Feature spec | 8575 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 15 |
| max_depth | 6 |
| min_child_samples | 5 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 5.0 |
| early_stopping_rounds | 50 |
| device | cpu |
