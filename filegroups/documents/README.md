# `filegroup/documents`

LightGBM specialist for `doc`, `docm`, `docx`, `dotx`, `hta`, `html`, `markdown`, `msg`, `odf`, `ole`, `ole_doc`, `oledoc`, `ooxml`, `pdf`, `postscript`, `potm`, `potx`, `ppam`, `ppsm`, `ppt`, `pptm`, `pptx`, `rtf`, `sldm`, `sldx`, `tex`, `xlam`, `xls`, `xlsb`, `xlsm`, `xlsx`, `xltm`, `xltx`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `documents`). ROC 0.999940, PR 0.999706, F1 0.9944 on 423,691 rows (54,681 mal / 369,010 ben).

## Routing

Files matching `documents` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 2,540,446 (327,326 mal / 2,213,120 ben) |
| Feature spec | 11815 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
