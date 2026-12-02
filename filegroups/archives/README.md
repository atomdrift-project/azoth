# `filegroup/archives`

LightGBM specialist for `7z`, `apk`, `apk_alpine`, `apk_android`, `asar`, `cab`, `chm`, `composer`, `conda`, `cpan`, `cpio`, `cran`, `crate`, `crx`, `deb`, `dmg`, `ear`, `egg`, `flatpak`, `gem`, `gentoo_binpkg`, `gentoobinpkg`, `go_module`, `hackage`, `hex`, `ipa`, `iso`, `jar`, `msi`, `msix`, `npm`, `nupkg`, `oci_image`, `ociimage`, `phar`, `pkg`, `pkg_arch`, `pkg_freebsd`, `pkg_macos`, `pub`, `python_sdist`, `pythonsdist`, `rar`, `rpa`, `rpm`, `snap`, `squashfs`, `tar`, `tar.bz2`, `tar.gz`, `tar.xz`, `tar.zst`, `tgz`, `vhd`, `vsix`, `war`, `whl`, `xbps`, `xpi`, `zip`. Member of the Azoth routed ensemble; bundle root: [../..](../..).

Level labels use the [shared pool-adjusted FP allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; L1 allows one; L25 adds an estimated 24 FP/100M beyond the initial FP.

## Performance

Training-time benchmark only (no test-partition rows for `archives`). ROC 0.910379, PR 0.875828, F1 0.8892 on 253,574 rows (30,610 mal / 222,964 ben).

## Routing

Files matching `archives` are scored by none. The ensemble's decisions apply the saved routing policy, including every level at or below the requested level. Ranking metrics use the signed distance from that policy's decision boundary. See [`route_policies.md`](../../route_policies.md).

## Training

| Parameter | Value |
|---|---:|
| Algorithm | LightGBM binary classifier |
| Train rows | 1,498,049 (155,492 mal / 1,342,557 ben) |
| Feature spec | 53135 features (`route_specific`) |
| n_estimators | 400 |
| num_leaves | 96 |
| max_depth | 12 |
| min_child_samples | 100 |
| learning_rate | 0.05 |
| subsample / colsample | 0.8 / 0.8 |
| reg_alpha / reg_lambda | 0.0 / 1.0 |
| early_stopping_rounds | 50 |
| device | auto |
