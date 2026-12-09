# `filetype/pkg_info`

LightGBM specialist for `pkg-info`, `pkg_info`, `pkginfo`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `pkg_info` slice of the locked test partition: 202 malware / 2,179 benign (2,381 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 6000 | Brier |
|---:|---:|---:|---:|---:|
| 0.997074 | 0.999705 | 0.616438 | 44.55% | - |

## Specialist Performance

`filetypes/pkg_info` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 6000 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.999353 | 0.999939 | 0.000000 | 0.00% | 0.0204 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="pkg_info: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 6000 reported operating point.

## Routing

Files matching `pkg_info` are scored by `filegroups/config`, `filetypes/pkg_info`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 14,312 (1,163 mal / 13,149 ben) |
| Feature spec | 1379 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 32 |
| max_depth | 12 |
| min_child_samples | 10 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 5 |
| early_stopping_rounds | 25 |
| device | auto |
