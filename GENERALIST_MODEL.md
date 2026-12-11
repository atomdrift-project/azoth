# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 6469101 | 0.974210 | 0.914841 | 0.4511 | 0.9969 | -0.022690 | 0.9971 | -0.082259 |
| `dex` | 172 | 0.999173 | 0.998881 | 0.0000 | — | - | — | - |
| `kotlin` | 14,019 | 0.993830 | 0.979174 | 0.0012 | — | - | — | - |
| `elf` | 175,697 | 0.999827 | 0.999483 | 0.7912 | 0.9887 | +0.011127 | 0.9902 | +0.009283 |
| `pdf` | 26,576 | 0.957068 | 0.991938 | 0.0496 | 0.9878 | -0.030732 | 0.9901 | +0.001838 |
| `batch` | 24,634 | 0.823716 | 0.972078 | 0.0000 | — | - | — | - |
| `gem` | 16,950 | 0.674966 | 0.592897 | 0.0000 | — | - | — | - |
| `ole_doc` | 14,078 | 0.972087 | 0.992733 | 0.2643 | — | - | — | - |
| `java_class` | 205,626 | 0.869226 | 0.340818 | 0.0000 | — | - | — | - |
| `dmg` | 144 | 0.974603 | 0.971125 | 0.0000 | — | - | — | - |
| `json` | 89,321 | 0.999239 | 0.980995 | 0.0000 | — | - | — | - |
| `ooxml` | 9,550 | 0.645091 | 0.947156 | 0.0000 | — | - | — | - |
| `lnk` | 730 | 0.884438 | 0.973261 | 0.0000 | — | - | — | - |
| `vbs` | 2,653 | 0.987600 | 0.995801 | 0.0073 | — | - | — | - |
| `java` | 31,904 | 0.967863 | 0.432860 | 0.0000 | — | - | — | - |
| `rtf` | 1,009 | 0.986654 | 0.998125 | 0.0000 | — | - | — | - |
| `cab` | 168 | 1.000000 | 1.000000 | 0.3230 | — | - | — | - |
| `lua` | 4,677 | 0.999299 | 0.969802 | 0.0000 | — | - | — | - |
| `powershell` | 4,679 | 0.993996 | 0.990257 | 0.0651 | — | - | — | - |
| `shell` | 114,036 | 0.998749 | 0.994432 | 0.0450 | — | - | — | - |
| `package.json` | 121,047 | 0.999335 | 0.997291 | 0.0000 | — | - | — | - |
| `html` | 111,683 | 0.998614 | 0.996390 | 0.0359 | — | - | — | - |
| `macho` | 12,487 | 0.999441 | 0.992426 | 0.2032 | — | - | — | - |
| `ruby` | 85,323 | 0.778552 | 0.222339 | 0.0000 | — | - | — | - |
| `jar` | 6,490 | 0.987771 | 0.966964 | 0.0435 | — | - | — | - |
| `7z` | 1,238 | 0.987376 | 0.999014 | 0.5162 | — | - | — | - |
| `pe` | 254,070 | 0.996792 | 0.999331 | 0.5957 | 0.9982 | -0.001408 | 0.9983 | +0.001031 |
| `php` | 124,807 | 0.996728 | 0.947165 | 0.1380 | — | - | — | - |
| `static-lib` | 2,376 | 0.954416 | 0.703913 | 0.0000 | — | - | — | - |
| `python_sdist` | 3,349 | 0.936125 | 0.929220 | 0.1181 | — | - | — | - |
| `vsix` | 1,119 | 0.980468 | 0.862660 | 0.0000 | — | - | — | - |
| `msi` | 801 | 0.962150 | 0.992670 | 0.0089 | — | - | — | - |
| `png` | 65,060 | 0.923912 | 0.163811 | 0.0000 | — | - | — | - |
| `perl` | 11,321 | 0.999844 | 0.970072 | 0.0000 | — | - | — | - |
| `apk_android` | 973 | 0.734995 | 0.946753 | 0.0147 | — | - | — | - |
| `pkg_info` | 9,749 | 0.559922 | 0.309955 | 0.0000 | — | - | — | - |
| `dos_com` | 1,309 | 0.927094 | 0.996943 | 0.0095 | — | - | — | - |
| `javascript` | 1,888,674 | 0.994501 | 0.934370 | 0.0488 | — | - | — | - |
| `makefile` | 13,498 | 0.927039 | 0.576802 | 0.0000 | — | - | — | - |
| `python_bytecode` | 134,012 | 0.972809 | 0.832421 | 0.0000 | — | - | — | - |
| `tar` | 30,487 | 0.986705 | 0.969847 | 0.3623 | — | - | — | - |
| `python` | 323,076 | 0.989314 | 0.881040 | 0.0000 | — | - | — | - |
| `zip` | 34,534 | 0.906701 | 0.938585 | 0.2193 | — | - | — | - |
| `csharp` | 16,139 | 0.955893 | 0.596702 | 0.0000 | — | - | — | - |
| `xml` | 48,391 | 0.972427 | 0.575316 | 0.0000 | — | - | — | - |
| `npm` | 135,030 | 0.978155 | 0.894230 | 0.1134 | — | - | — | - |
| `go_module` | 17,699 | 0.970821 | 0.720335 | 0.0000 | — | - | — | - |
| `whl` | 15,879 | 0.984323 | 0.894357 | 0.0000 | — | - | — | - |
| `jpeg` | 6,567 | 0.840742 | 0.352909 | 0.0000 | — | - | — | - |
| `c` | 275,039 | 0.943101 | 0.518065 | 0.0000 | — | - | — | - |
| `crx` | 2,608 | 0.979253 | 0.877153 | 0.0000 | — | - | — | - |
| `go` | 419,808 | 0.912855 | 0.447347 | 0.0000 | — | - | — | - |
| `rust` | 224,925 | 0.993395 | 0.537002 | 0.0000 | — | - | — | - |
| `text` | 164,959 | 0.804496 | 0.162481 | 0.0000 | — | - | — | - |
| `markdown` | 171,082 | 0.884505 | 0.285177 | 0.0000 | — | - | — | - |
| `jsp` | 89 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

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
