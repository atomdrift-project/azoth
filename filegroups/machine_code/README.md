# `filegroup/machine_code`

LightGBM specialist for `dos_com`, `fat_boot_sector`, `shellcode`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `machine_code`). ROC 0.988676, PR 0.998940, F1 0.9909 on 1,413 rows (1,303 mal / 110 ben).

## Routing

Files matching `machine_code` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 5,950 (5,287 mal / 663 ben) |
| Feature spec | 9207 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 15 |
| max_depth | 6 |
| min_child_samples | 5 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 5.0 |
| early_stopping_rounds | 50 |
| device | cpu |
