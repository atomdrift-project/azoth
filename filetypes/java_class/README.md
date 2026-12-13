# `filetype/java_class`

LightGBM specialist for `java_class`, `javaclass`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `java_class` slice of the locked test partition: 1,695 malware / 205,644 benign (207,339 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier |
|---:|---:|---:|---:|---:|
| 0.999443 | 0.999993 | 0.986244 | 97.29% | - |

## Specialist Performance

`filetypes/java_class` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.862835 | 0.998505 | 0.413664 | 26.08% | 0.0047 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="java_class: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1250 reported operating point.

## Routing

Files matching `java_class` are scored by `filegroups/bytecode`, `filetypes/java_class`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 1,251,286 (10,288 mal / 1,240,998 ben) |
| Feature spec | 1179 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
