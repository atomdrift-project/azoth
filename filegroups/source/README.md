# `filegroup/source`

LightGBM specialist for `c`, `clojure`, `cpp`, `csharp`, `elixir`, `go`, `groovy`, `java`, `kotlin`, `objc`, `objective_c`, `objectivec`, `rust`, `scala`, `swift`, `zig`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `source`). ROC 0.997543, PR 0.936478, F1 0.8866 on 1,243,732 rows (6,594 mal / 1,237,138 ben).

## Routing

Files matching `source` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 7,452,071 (42,727 mal / 7,409,344 ben) |
| Feature spec | 1757 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
