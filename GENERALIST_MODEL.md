# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 8111421 | 0.983892 | 0.926557 | 0.2847 | 0.9969 | -0.013008 | 0.9971 | -0.070543 |
| `applescript` | 229 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `dex` | 209 | 0.999622 | 0.999456 | 0.0000 | — | - | — | - |
| `kotlin` | 16,638 | 0.995675 | 0.982361 | 0.0000 | — | - | — | - |
| `elf` | 198,795 | 0.999874 | 0.999525 | 0.6453 | 0.9887 | +0.011174 | 0.9902 | +0.009325 |
| `ooxml` | 9,632 | 0.719281 | 0.960179 | 0.0000 | — | - | — | - |
| `static-lib` | 2,376 | 0.992347 | 0.828841 | 0.0000 | — | - | — | - |
| `gem` | 17,026 | 0.638861 | 0.592377 | 0.0000 | — | - | — | - |
| `ole_doc` | 14,250 | 0.973052 | 0.992757 | 0.0178 | — | - | — | - |
| `pdf` | 26,934 | 0.973781 | 0.994523 | 0.0000 | 0.9878 | -0.014019 | 0.9901 | +0.004423 |
| `batch` | 25,386 | 0.950113 | 0.988504 | 0.0000 | — | - | — | - |
| `package.json` | 162,265 | 0.999895 | 0.997449 | 0.0000 | — | - | — | - |
| `ruby` | 91,020 | 0.963328 | 0.469858 | 0.0000 | — | - | — | - |
| `vbs` | 2,834 | 0.989907 | 0.996001 | 0.0010 | — | - | — | - |
| `rtf` | 1,030 | 0.963220 | 0.994274 | 0.0000 | — | - | — | - |
| `pkg_info` | 12,253 | 0.830589 | 0.496298 | 0.0000 | — | - | — | - |
| `html` | 136,264 | 0.999051 | 0.996862 | 0.0000 | — | - | — | - |
| `java_class` | 208,604 | 0.836214 | 0.413754 | 0.0000 | — | - | — | - |
| `dmg` | 150 | 0.974057 | 0.968049 | 0.0000 | — | - | — | - |
| `lua` | 5,832 | 0.999467 | 0.969027 | 0.0000 | — | - | — | - |
| `7z` | 1,297 | 0.989024 | 0.998743 | 0.2906 | — | - | — | - |
| `powershell` | 15,852 | 0.997525 | 0.990820 | 0.0022 | — | - | — | - |
| `macho` | 15,992 | 0.999613 | 0.994064 | 0.4106 | — | - | — | - |
| `json` | 123,390 | 0.999915 | 0.971149 | 0.0000 | — | - | — | - |
| `tar` | 35,836 | 0.988596 | 0.971624 | 0.0076 | — | - | — | - |
| `shell` | 156,046 | 0.999845 | 0.994719 | 0.0017 | — | - | — | - |
| `java` | 44,281 | 0.985274 | 0.544777 | 0.0000 | — | - | — | - |
| `jar` | 7,088 | 0.991059 | 0.967501 | 0.0099 | — | - | — | - |
| `pe` | 277,998 | 0.998107 | 0.999451 | 0.3774 | 0.9982 | -0.000093 | 0.9983 | +0.001151 |
| `vsix` | 1,125 | 0.955068 | 0.875452 | 0.0000 | — | - | — | - |
| `php` | 227,429 | 0.999663 | 0.966082 | 0.0000 | — | - | — | - |
| `python_sdist` | 3,517 | 0.937066 | 0.932241 | 0.0667 | — | - | — | - |
| `python_bytecode` | 155,457 | 0.964935 | 0.850990 | 0.0000 | — | - | — | - |
| `msi` | 786 | 0.952744 | 0.990548 | 0.0031 | — | - | — | - |
| `lnk` | 738 | 0.952608 | 0.988027 | 0.0000 | — | - | — | - |
| `makefile` | 17,638 | 0.963117 | 0.650372 | 0.0000 | — | - | — | - |
| `npm` | 166,214 | 0.992932 | 0.957041 | 0.0824 | — | - | — | - |
| `dos_com` | 1,316 | 0.950427 | 0.997572 | 0.0079 | — | - | — | - |
| `rust` | 242,722 | 0.999312 | 0.644784 | 0.0000 | — | - | — | - |
| `png` | 72,194 | 0.849608 | 0.127716 | 0.0000 | — | - | — | - |
| `python` | 420,615 | 0.998461 | 0.902052 | 0.0000 | — | - | — | - |
| `javascript` | 2,423,275 | 0.998891 | 0.957505 | 0.0034 | — | - | — | - |
| `apk_android` | 1,074 | 0.800733 | 0.945443 | 0.0279 | — | - | — | - |
| `whl` | 18,007 | 0.985563 | 0.900737 | 0.0000 | — | - | — | - |
| `nupkg` | 11,370 | 0.758825 | 0.711827 | 0.0000 | — | - | — | - |
| `perl` | 18,031 | 0.999831 | 0.957178 | 0.0000 | — | - | — | - |
| `c` | 315,970 | 0.968178 | 0.561727 | 0.0000 | — | - | — | - |
| `zip` | 37,460 | 0.909835 | 0.937626 | 0.1332 | — | - | — | - |
| `xml` | 59,066 | 0.986356 | 0.659499 | 0.0000 | — | - | — | - |
| `go_module` | 44,946 | 0.983557 | 0.787213 | 0.0000 | — | - | — | - |
| `crx` | 2,847 | 0.981277 | 0.866316 | 0.0000 | — | - | — | - |
| `go` | 576,341 | 0.972322 | 0.516135 | 0.0000 | — | - | — | - |
| `jpeg` | 7,604 | 0.859813 | 0.350686 | 0.0000 | — | - | — | - |
| `text` | 221,453 | 0.875793 | 0.177699 | 0.0000 | — | - | — | - |
| `markdown` | 254,483 | 0.854301 | 0.289984 | 0.0000 | — | - | — | - |
| `csharp` | 21,449 | 0.973272 | 0.661707 | 0.0000 | — | - | — | - |
| `cab` | 222 | 1.000000 | 1.000000 | 0.1215 | — | - | — | - |
| `jsp` | 101 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `asp` | 81 | 0.998137 | 0.998582 | 0.0000 | — | - | — | - |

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
