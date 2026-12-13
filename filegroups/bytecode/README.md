# `filegroup/bytecode`

LightGBM specialist for `beam`, `dex`, `java_class`, `javaclass`, `pyc`, `python-bytecode`, `python_bytecode`, `rpyc`, `wasm`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `bytecode`). ROC 0.999972, PR 0.998836, F1 0.9909 on 362,480 rows (1,982 mal / 360,498 ben).

## Routing

Files matching `bytecode` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 2,193,281 (11,884 mal / 2,181,397 ben) |
| Feature spec | 19791 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 5 |
| early_stopping_rounds | 25 |
| device | auto |
