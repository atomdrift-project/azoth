# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 8394960 | 0.981363 | 0.924749 | 0.3717 | 0.9969 | -0.015537 | 0.9971 | -0.072351 |
| `applescript` | 230 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `kotlin` | 16,754 | 0.992095 | 0.970656 | 0.0000 | — | - | — | - |
| `elf` | 204,513 | 0.999843 | 0.999457 | 0.7304 | 0.9887 | +0.011143 | 0.9902 | +0.009257 |
| `dex` | 215 | 0.999551 | 0.999332 | 0.0000 | — | - | — | - |
| `static-lib` | 2,366 | 0.989996 | 0.818181 | 0.0000 | — | - | — | - |
| `ooxml` | 9,671 | 0.698344 | 0.951657 | 0.0000 | — | - | — | - |
| `pdf` | 26,984 | 0.967853 | 0.993268 | 0.0000 | 0.9878 | -0.019947 | 0.9901 | +0.003168 |
| `ole_doc` | 14,517 | 0.974611 | 0.992669 | 0.0721 | — | - | — | - |
| `pkg_info` | 14,020 | 0.947604 | 0.626636 | 0.0000 | — | - | — | - |
| `batch` | 25,691 | 0.949173 | 0.987415 | 0.0000 | — | - | — | - |
| `gem` | 17,264 | 0.797776 | 0.596278 | 0.0063 | — | - | — | - |
| `html` | 138,184 | 0.998703 | 0.996650 | 0.0000 | — | - | — | - |
| `rtf` | 1,030 | 0.965750 | 0.994655 | 0.0000 | — | - | — | - |
| `lua` | 5,917 | 0.999220 | 0.973364 | 0.0000 | — | - | — | - |
| `vbs` | 2,843 | 0.984401 | 0.994040 | 0.0051 | — | - | — | - |
| `dmg` | 150 | 0.973199 | 0.967524 | 0.1667 | — | - | — | - |
| `package.json` | 163,260 | 0.999947 | 0.997990 | 0.0000 | — | - | — | - |
| `java_class` | 208,906 | 0.821276 | 0.392154 | 0.0000 | — | - | — | - |
| `7z` | 1,298 | 0.985441 | 0.998074 | 0.3970 | — | - | — | - |
| `json` | 133,336 | 0.999904 | 0.971467 | 0.0000 | — | - | — | - |
| `ruby` | 137,924 | 0.987158 | 0.518047 | 0.0000 | — | - | — | - |
| `lnk` | 738 | 0.944352 | 0.985961 | 0.0000 | — | - | — | - |
| `pe` | 278,415 | 0.998591 | 0.999586 | 0.4948 | 0.9982 | +0.000391 | 0.9983 | +0.001286 |
| `tar` | 40,545 | 0.990080 | 0.972265 | 0.0166 | — | - | — | - |
| `shell` | 160,275 | 0.999809 | 0.994713 | 0.0042 | — | - | — | - |
| `vsix` | 1,127 | 0.955302 | 0.863494 | 0.0000 | — | - | — | - |
| `msi` | 786 | 0.958328 | 0.991545 | 0.0031 | — | - | — | - |
| `macho` | 16,453 | 0.999576 | 0.993235 | 0.5434 | — | - | — | - |
| `python_bytecode` | 163,158 | 0.967660 | 0.859110 | 0.0000 | — | - | — | - |
| `png` | 73,799 | 0.932842 | 0.172640 | 0.0000 | — | - | — | - |
| `python_sdist` | 3,543 | 0.947129 | 0.934819 | 0.2406 | — | - | — | - |
| `powershell` | 15,921 | 0.996931 | 0.990054 | 0.0109 | — | - | — | - |
| `php` | 267,861 | 0.999490 | 0.966317 | 0.0081 | — | - | — | - |
| `javascript` | 2,449,716 | 0.998577 | 0.954924 | 0.0062 | — | - | — | - |
| `npm` | 166,797 | 0.992823 | 0.958478 | 0.1950 | — | - | — | - |
| `dos_com` | 1,317 | 0.947825 | 0.997472 | 0.1308 | — | - | — | - |
| `nupkg` | 11,371 | 0.750091 | 0.710675 | 0.0000 | — | - | — | - |
| `jar` | 7,155 | 0.987158 | 0.965758 | 0.0320 | — | - | — | - |
| `makefile` | 17,830 | 0.981075 | 0.683047 | 0.0000 | — | - | — | - |
| `perl` | 18,079 | 0.999890 | 0.966890 | 0.0000 | — | - | — | - |
| `go_module` | 45,409 | 0.987258 | 0.798177 | 0.0303 | — | - | — | - |
| `apk_android` | 1,076 | 0.866272 | 0.962990 | 0.0324 | — | - | — | - |
| `whl` | 19,227 | 0.984421 | 0.901631 | 0.0000 | — | - | — | - |
| `rust` | 271,202 | 0.999489 | 0.658875 | 0.0000 | — | - | — | - |
| `csharp` | 21,595 | 0.986209 | 0.698099 | 0.0000 | — | - | — | - |
| `python` | 463,509 | 0.998283 | 0.901913 | 0.0013 | — | - | — | - |
| `zip` | 40,047 | 0.906613 | 0.934179 | 0.1878 | — | - | — | - |
| `c` | 321,490 | 0.973318 | 0.571165 | 0.0000 | — | - | — | - |
| `java` | 46,855 | 0.975142 | 0.537523 | 0.0000 | — | - | — | - |
| `go` | 579,964 | 0.990401 | 0.539732 | 0.0000 | — | - | — | - |
| `crx` | 2,848 | 0.978834 | 0.868050 | 0.0000 | — | - | — | - |
| `jpeg` | 7,842 | 0.866155 | 0.354727 | 0.0000 | — | - | — | - |
| `xml` | 59,210 | 0.986233 | 0.655130 | 0.0000 | — | - | — | - |
| `text` | 232,018 | 0.859006 | 0.172593 | 0.0000 | — | - | — | - |
| `markdown` | 260,494 | 0.792621 | 0.289225 | 0.0000 | — | - | — | - |
| `cab` | 224 | 0.998584 | 0.999536 | 0.1720 | — | - | — | - |
| `jsp` | 101 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `asp` | 81 | 0.998758 | 0.999065 | 0.0000 | — | - | — | - |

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
