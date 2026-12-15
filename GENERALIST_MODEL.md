# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 7812123 | 0.972677 | 0.909623 | 0.2853 | 0.9969 | -0.024223 | 0.9971 | -0.087477 |
| `applescript` | 220 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `dex` | 199 | 0.999381 | 0.999154 | 0.0000 | — | - | — | - |
| `kotlin` | 16,439 | 0.994181 | 0.976971 | 0.0000 | — | - | — | - |
| `elf` | 197,525 | 0.999836 | 0.999469 | 0.6647 | 0.9887 | +0.011136 | 0.9902 | +0.009269 |
| `ooxml` | 9,600 | 0.656529 | 0.946548 | 0.0000 | — | - | — | - |
| `pkg_info` | 11,450 | 0.565598 | 0.308119 | 0.0000 | — | - | — | - |
| `gem` | 17,018 | 0.674628 | 0.593666 | 0.0000 | — | - | — | - |
| `ole_doc` | 14,205 | 0.972695 | 0.992703 | 0.0015 | — | - | — | - |
| `pdf` | 26,793 | 0.956391 | 0.991405 | 0.0000 | 0.9878 | -0.031409 | 0.9901 | +0.001305 |
| `batch` | 25,181 | 0.819599 | 0.965677 | 0.0000 | — | - | — | - |
| `static-lib` | 2,386 | 0.954658 | 0.703937 | 0.0000 | — | - | — | - |
| `vbs` | 2,823 | 0.988152 | 0.995508 | 0.0010 | — | - | — | - |
| `ruby` | 89,907 | 0.780267 | 0.222733 | 0.0000 | — | - | — | - |
| `rtf` | 1,028 | 0.987761 | 0.998041 | 0.0000 | — | - | — | - |
| `dmg` | 150 | 0.974057 | 0.968405 | 0.0000 | — | - | — | - |
| `java_class` | 208,376 | 0.870190 | 0.349792 | 0.0000 | — | - | — | - |
| `json` | 118,738 | 0.999044 | 0.976531 | 0.0000 | — | - | — | - |
| `lua` | 5,768 | 0.999320 | 0.968715 | 0.0000 | — | - | — | - |
| `7z` | 1,274 | 0.987219 | 0.998809 | 0.3992 | — | - | — | - |
| `powershell` | 5,839 | 0.993798 | 0.989629 | 0.0022 | — | - | — | - |
| `vsix` | 1,123 | 0.966636 | 0.864561 | 0.0000 | — | - | — | - |
| `html` | 133,653 | 0.998575 | 0.996239 | 0.0000 | — | - | — | - |
| `shell` | 148,056 | 0.998746 | 0.993221 | 0.0175 | — | - | — | - |
| `macho` | 15,458 | 0.999567 | 0.993122 | 0.0000 | — | - | — | - |
| `package.json` | 158,072 | 0.999317 | 0.996120 | 0.0000 | — | - | — | - |
| `pe` | 275,510 | 0.997560 | 0.999332 | 0.3739 | 0.9982 | -0.000640 | 0.9983 | +0.001032 |
| `python_sdist` | 3,496 | 0.935767 | 0.927023 | 0.0381 | — | - | — | - |
| `python_bytecode` | 153,787 | 0.974993 | 0.849065 | 0.0000 | — | - | — | - |
| `java` | 42,766 | 0.966360 | 0.413310 | 0.0000 | — | - | — | - |
| `lnk` | 738 | 0.884262 | 0.973433 | 0.0000 | — | - | — | - |
| `msi` | 801 | 0.961402 | 0.992471 | 0.0030 | — | - | — | - |
| `apk_android` | 1,060 | 0.750748 | 0.942038 | 0.0000 | — | - | — | - |
| `png` | 71,182 | 0.926376 | 0.160260 | 0.0000 | — | - | — | - |
| `dos_com` | 1,315 | 0.928897 | 0.996689 | 0.0000 | — | - | — | - |
| `jar` | 7,051 | 0.986651 | 0.965929 | 0.0033 | — | - | — | - |
| `tar` | 34,095 | 0.986972 | 0.967777 | 0.2816 | — | - | — | - |
| `perl` | 12,874 | 0.999847 | 0.966994 | 0.0000 | — | - | — | - |
| `makefile` | 17,173 | 0.944367 | 0.629036 | 0.0000 | — | - | — | - |
| `zip` | 37,253 | 0.906935 | 0.935984 | 0.1349 | — | - | — | - |
| `npm` | 163,068 | 0.984743 | 0.925025 | 0.0224 | — | - | — | - |
| `nupkg` | 9,172 | 0.750140 | 0.488594 | 0.0000 | — | - | — | - |
| `c` | 311,034 | 0.938004 | 0.526128 | 0.0000 | — | - | — | - |
| `python` | 400,266 | 0.988633 | 0.876363 | 0.0000 | — | - | — | - |
| `go_module` | 43,046 | 0.953221 | 0.516699 | 0.0000 | — | - | — | - |
| `whl` | 17,507 | 0.981885 | 0.878788 | 0.0000 | — | - | — | - |
| `crx` | 2,847 | 0.976775 | 0.857158 | 0.0000 | — | - | — | - |
| `xml` | 56,457 | 0.973080 | 0.582845 | 0.0000 | — | - | — | - |
| `go` | 561,939 | 0.913568 | 0.445556 | 0.0000 | — | - | — | - |
| `jpeg` | 7,521 | 0.847102 | 0.348560 | 0.0000 | — | - | — | - |
| `csharp` | 21,097 | 0.950537 | 0.566848 | 0.0000 | — | - | — | - |
| `javascript` | 2,358,435 | 0.993726 | 0.924395 | 0.0081 | — | - | — | - |
| `text` | 215,573 | 0.800352 | 0.161310 | 0.0000 | — | - | — | - |
| `cab` | 208 | 1.000000 | 1.000000 | 0.1754 | — | - | — | - |
| `rust` | 240,383 | 0.993191 | 0.531253 | 0.0000 | — | - | — | - |
| `php` | 144,566 | 0.996208 | 0.945217 | 0.0000 | — | - | — | - |
| `jsp` | 99 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `asp` | 81 | 0.998123 | 0.998642 | 0.0000 | — | - | — | - |
| `markdown` | 237,524 | 0.864320 | 0.262892 | 0.0000 | — | - | — | - |

## Training

- Algorithm: LightGBM binary classifier: estimators=?, num_leaves=?, max_depth=?, min_child_samples=?, learning_rate=?, subsample=?, colsample=?, reg_alpha=?, reg_lambda=?, early_stop=?, device=cpu.
- Feature spec: `general/feature_spec.json` (128,071 features)
- Split: 75% train / 12.5% dev / 12.5% test, SHA256-deterministic. The model is fit on train. Calibrators and FPR0..FPR20 thresholds are fit on dev. The numbers above come from test.

## Training-time evaluation

The training pipeline reports metrics on a hard-pool holdout — a curated subset of train, used for early stopping and hyperparameter selection. These numbers run hot because the pool is selected for difficulty during training, not after. The per-filetype table above is the better reference for production expectations.

- Accuracy: -
- F1: -
- ROC AUC: -
- Average Precision: -
- Brier: -
