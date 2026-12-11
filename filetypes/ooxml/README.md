# `filetype/ooxml`

LightGBM specialist for `docm`, `docx`, `dotx`, `ooxml`, `potm`, `potx`, `ppam`, `ppsm`, `pptm`, `pptx`, `sldm`, `sldx`, `xlam`, `xlsb`, `xlsm`, `xlsx`, `xltm`, `xltx`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `ooxml` slice of the locked test partition: 8,517 malware / 1,033 benign (9,550 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR 1500 | Brier |
|---:|---:|---:|---:|---:|
| 0.999923 | 0.999369 | 0.976694 | 95.46% | - |

## Specialist Performance

`filetypes/ooxml` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR 1500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.999972 | 0.999770 | 0.973237 | 94.79% | 0.0059 | — |

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="ooxml: recall by FP level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted FP level. L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR 1500 reported operating point.

## Routing

Files matching `ooxml` are scored by `filegroups/documents`, `filetypes/ooxml`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 55,077 (50,867 mal / 4,210 ben) |
| Feature spec | 8861 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 1 |
| early_stopping_rounds | 25 |
| device | auto |
