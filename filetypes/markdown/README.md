# `filetype/markdown`

LightGBM specialist for `markdown`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `markdown` slice of the locked test partition: 33 malware / 212,924 benign (212,957 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier |
|---:|---:|---:|---:|---:|
| 0.361039 | 0.997423 | 0.166667 | 9.09% | - |

## Specialist Performance

`filetypes/markdown` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.298920 | 0.934040 | 0.058824 | 3.03% | 0.0001 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="markdown: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1250 reported operating point.

## Routing

Files matching `markdown` are scored by `filegroups/documents`, `filetypes/markdown`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 1,176,249 (103 mal / 1,176,146 ben) |
| Feature spec | 4154 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 50 |
| device | cpu |
