# `filegroup/config`

LightGBM specialist for `cargo.lock`, `cargo.toml`, `cargolock`, `chrome-manifest`, `chrome_manifest`, `chromemanifest`, `composer.json`, `composer.lock`, `composerjson`, `composerlock`, `desktop-entry`, `desktop_entry`, `gemfile.lock`, `gemfilelock`, `github-actions`, `github_actions`, `githubactions`, `go.mod`, `go.sum`, `gomod`, `gosum`, `gyp`, `json`, `lnk`, `nib`, `package-lock.json`, `package.json`, `packagejson`, `pipfile.lock`, `pipfilelock`, `pkg-info`, `pkg_info`, `pkginfo`, `plist`, `pnpm-lock`, `pnpm-lock.yaml`, `pnpm.lock`, `pnpmlock`, `poetry.lock`, `poetrylock`, `pyproject.toml`, `reg`, `registry`, `requirements.txt`, `requirementstxt`, `src_info`, `srcinfo`, `systemd`, `systemd_service`, `vsix_manifest`, `vsixmanifest`, `xml`, `yaml`, `yara`, `yarn.lock`, `yarnlock`, `yml`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `config`). ROC 0.998764, PR 0.975492, F1 0.9445 on 510,576 rows (2,704 mal / 507,872 ben).

## Routing

Files matching `config` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 3,066,560 (19,132 mal / 3,047,428 ben) |
| Feature spec | 11348 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 25 |
| device | auto |
