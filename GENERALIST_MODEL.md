# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 2451887 | 0.975386 | 0.936433 | 0.2621 | 0.9969 | -0.021514 | 0.9971 | -0.060667 |
| `kotlin` | 10,155 | 0.994380 | 0.986713 | 0.0012 | — | - | — | - |
| `elf` | 127,147 | 0.999853 | 0.999607 | 0.7167 | 0.9887 | +0.011153 | 0.9902 | +0.009407 |
| `batch` | 23,405 | 0.789102 | 0.983108 | 0.0000 | — | - | — | - |
| `pdf` | 26,013 | 0.938107 | 0.989947 | 0.0000 | 0.9878 | -0.049693 | 0.9901 | -0.000153 |
| `static-lib` | 2,012 | 0.957296 | 0.705235 | 0.0000 | — | - | — | - |
| `gem` | 16,594 | 0.674242 | 0.586213 | 0.0000 | — | - | — | - |
| `ole_doc` | 13,872 | 0.971091 | 0.992737 | 0.3210 | — | - | — | - |
| `ooxml` | 9,220 | 0.575401 | 0.955126 | 0.1865 | — | - | — | - |
| `lnk` | 700 | 0.877640 | 0.971029 | 0.0000 | — | - | — | - |
| `7z` | 1,176 | 0.987269 | 0.999333 | 0.5100 | — | - | — | - |
| `vbs` | 2,444 | 0.984446 | 0.995362 | 0.0011 | — | - | — | - |
| `html` | 71,696 | 0.998774 | 0.996869 | 0.0000 | — | - | — | - |
| `ruby` | 26,894 | 0.891954 | 0.359005 | 0.0000 | — | - | — | - |
| `java` | 24,084 | 0.978832 | 0.519226 | 0.0000 | — | - | — | - |
| `rtf` | 986 | 0.980923 | 0.997741 | 0.0000 | — | - | — | - |
| `json` | 41,315 | 0.999282 | 0.954471 | 0.0000 | — | - | — | - |
| `pkg_info` | 2,299 | 0.714248 | 0.384125 | 0.0000 | — | - | — | - |
| `shell` | 29,007 | 0.999020 | 0.995476 | 0.0336 | — | - | — | - |
| `powershell` | 1,617 | 0.993428 | 0.994925 | 0.0172 | — | - | — | - |
| `php` | 71,909 | 0.997524 | 0.954838 | 0.0198 | — | - | — | - |
| `macho` | 4,700 | 0.998238 | 0.987079 | 0.0000 | — | - | — | - |
| `pe` | 229,601 | 0.994739 | 0.999174 | 0.3057 | 0.9982 | -0.003461 | 0.9983 | +0.000874 |
| `java_class` | 187,037 | 0.883427 | 0.323535 | 0.0000 | — | - | — | - |
| `apk_android` | 784 | 0.677903 | 0.960889 | 0.0249 | — | - | — | - |
| `dmg` | 136 | 0.967777 | 0.960858 | 0.0000 | — | - | — | - |
| `perl` | 9,363 | 0.999754 | 0.957519 | 0.0000 | — | - | — | - |
| `python_sdist` | 2,660 | 0.939384 | 0.931370 | 0.0085 | — | - | — | - |
| `go` | 34,150 | 0.926424 | 0.573998 | 0.0000 | — | - | — | - |
| `msi` | 803 | 0.955755 | 0.991379 | 0.0030 | — | - | — | - |
| `png` | 56,407 | 0.934781 | 0.224805 | 0.0000 | — | - | — | - |
| `jar` | 4,898 | 0.989210 | 0.968020 | 0.0144 | — | - | — | - |
| `vsix` | 1,068 | 0.967711 | 0.788346 | 0.0000 | — | - | — | - |
| `javascript` | 250,861 | 0.994346 | 0.965244 | 0.0008 | — | - | — | - |
| `python_bytecode` | 126,398 | 0.973651 | 0.766411 | 0.0000 | — | - | — | - |
| `tar` | 22,500 | 0.985903 | 0.970858 | 0.0699 | — | - | — | - |
| `package.json` | 11,324 | 0.996663 | 0.987835 | 0.0000 | — | - | — | - |
| `csharp` | 11,227 | 0.964310 | 0.658342 | 0.0000 | — | - | — | - |
| `python` | 87,138 | 0.991221 | 0.892493 | 0.0000 | — | - | — | - |
| `makefile` | 7,477 | 0.957448 | 0.563069 | 0.0000 | — | - | — | - |
| `npm` | 91,028 | 0.979159 | 0.921665 | 0.0505 | — | - | — | - |
| `crx` | 2,596 | 0.969815 | 0.860616 | 0.0000 | — | - | — | - |
| `jpeg` | 5,222 | 0.878099 | 0.417940 | 0.0000 | — | - | — | - |
| `rust` | 46,299 | 0.990596 | 0.493759 | 0.0000 | — | - | — | - |
| `whl` | 12,894 | 0.972443 | 0.847538 | 0.0000 | — | - | — | - |
| `xml` | 43,393 | 0.969427 | 0.538926 | 0.0000 | — | - | — | - |
| `go_module` | 14,454 | 0.967296 | 0.707680 | 0.0000 | — | - | — | - |
| `github_actions` | 2,886 | 0.976091 | 0.544229 | 0.0000 | — | - | — | - |
| `zip` | 32,541 | 0.907318 | 0.939426 | 0.1907 | — | - | — | - |
| `c` | 202,825 | 0.959456 | 0.540058 | 0.0000 | — | - | — | - |
| `text` | 69,412 | 0.846775 | 0.204559 | 0.0000 | — | - | — | - |
| `markdown` | 28,960 | 0.900468 | 0.239856 | 0.0000 | — | - | — | - |
| `dos_com` | 1,269 | 0.944807 | 0.998841 | 0.0316 | — | - | — | - |
| `jsp` | 72 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

## Training

- Algorithm: LightGBM binary classifier: estimators=?, num_leaves=?, max_depth=?, min_child_samples=?, learning_rate=?, subsample=?, colsample=?, reg_alpha=?, reg_lambda=?, early_stop=?, device=cpu.
- Feature spec: `general/feature_spec.json` (128,071 features)
- Split: 75% train / 12.5% dev / 12.5% test, SHA256-deterministic. The model is fit on train. Calibrators and L0..L20 thresholds are fit on dev. The numbers above come from test.

## Training-time evaluation

The training pipeline reports metrics on a hard-pool holdout — a curated subset of train, used for early stopping and hyperparameter selection. These numbers run hot because the pool is selected for difficulty during training, not after. The per-filetype table above is the better reference for production expectations.

- Accuracy: -
- F1: -
- ROC AUC: -
- Average Precision: -
- Brier: -
