# `filetype/ooxml`

LightGBM specialist for `docm`, `docx`, `dotx`, `ooxml`, `potm`, `potx`, `ppam`, `ppsm`, `pptm`, `pptx`, `sldm`, `sldx`, `xlam`, `xlsb`, `xlsm`, `xlsx`, `xltm`, `xltx`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Ensemble Performance

Routed ensemble (general + filegroup + filetype where applicable) on the `ooxml` slice of the locked test partition: 8,519 malware / 1,081 benign (9,600 rows).

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier |
|---:|---:|---:|---:|---:|
| 0.999961 | 0.999695 | 0.992672 | 98.59% | - |

## Specialist Performance

`filetypes/ooxml` specialist scored alone on the same held-out slice, using its saved thresholds.

| PR AUC | ROC AUC | F1 | Recall @ FPR500 | Brier | Δ vs EMBER 2024 |
|---:|---:|---:|---:|---:|---:|
| 0.999971 | 0.999774 | 0.986437 | 97.32% | 0.0045 | — |

## Recall by false-positive-rate level (pool-adjusted)

<img src="recall_curve.svg" alt="ooxml: recall by false-positive-rate level (pool-adjusted)" height="300" />

Each curve plots recall at the route's pool-adjusted false-positive-rate level. FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md). The vertical dashed line marks the FPR500 reported operating point.

## Routing

Files matching `ooxml` are scored by `filegroups/documents`, `filetypes/ooxml`, `general`. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 57,458 (50,879 mal / 6,579 ben) |
| Feature spec | 9149 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 1 |
| early_stopping_rounds | 25 |
| device | auto |
