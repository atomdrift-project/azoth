# `filegroup/archives`

LightGBM specialist for `7z`, `apk`, `apk_alpine`, `apk_android`, `asar`, `cab`, `chm`, `composer`, `conda`, `cpan`, `cpio`, `cran`, `crate`, `crx`, `deb`, `dmg`, `ear`, `egg`, `flatpak`, `gem`, `gentoo_binpkg`, `gentoobinpkg`, `go_module`, `hackage`, `hex`, `ipa`, `iso`, `jar`, `msi`, `msix`, `npm`, `nupkg`, `oci_image`, `ociimage`, `phar`, `pkg`, `pkg_arch`, `pkg_freebsd`, `pkg_macos`, `pub`, `python_sdist`, `pythonsdist`, `rar`, `rpa`, `rpm`, `snap`, `squashfs`, `tar`, `tar.bz2`, `tar.gz`, `tar.xz`, `tar.zst`, `tgz`, `vhd`, `vsix`, `war`, `whl`, `xbps`, `xpi`, `zip`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

False-positive-rate levels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR1 allows one; FPR25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `archives`). ROC 0.999160, PR 0.993455, F1 0.9681 on 417,889 rows (31,583 mal / 386,306 ben).

## Routing

Files matching `archives` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 2,510,606 (191,616 mal / 2,318,990 ben) |
| Feature spec | 922313 features (`route_specific`) |
| n_estimators | 250 |
| num_leaves | 128 |
| max_depth | 12 |
| min_child_samples | 40 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0 / 2 |
| early_stopping_rounds | 0 |
| device | auto |
