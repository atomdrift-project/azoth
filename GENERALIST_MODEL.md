# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 2442320 | 0.971151 | 0.935260 | 0.3320 | 0.9969 | -0.025749 | 0.9971 | -0.061840 |
| `kotlin` | 10,195 | 0.988963 | 0.975897 | 0.0012 | — | - | — | - |
| `batch` | 23,399 | 0.798749 | 0.984317 | 0.0002 | — | - | — | - |
| `pdf` | 26,011 | 0.944752 | 0.990873 | 0.0000 | 0.9878 | -0.043048 | 0.9901 | +0.000773 |
| `ole_doc` | 13,868 | 0.971282 | 0.992778 | 0.3662 | — | - | — | - |
| `static-lib` | 2,015 | 0.982163 | 0.784204 | 0.0000 | — | - | — | - |
| `vbs` | 2,438 | 0.976716 | 0.993470 | 0.0097 | — | - | — | - |
| `lnk` | 700 | 0.948391 | 0.986081 | 0.0000 | — | - | — | - |
| `ooxml` | 9,220 | 0.523626 | 0.950837 | 0.1939 | — | - | — | - |
| `7z` | 1,175 | 0.987795 | 0.999359 | 0.5482 | — | - | — | - |
| `gem` | 16,486 | 0.827602 | 0.585973 | 0.0000 | — | - | — | - |
| `json` | 41,248 | 0.996896 | 0.985176 | 0.0000 | — | - | — | - |
| `package.json` | 11,324 | 0.999892 | 0.999672 | 0.0000 | — | - | — | - |
| `elf` | 127,035 | 0.999824 | 0.999519 | 0.7805 | 0.9887 | +0.011124 | 0.9902 | +0.009319 |
| `java` | 24,080 | 0.955397 | 0.501071 | 0.0000 | — | - | — | - |
| `ruby` | 26,887 | 0.860182 | 0.338814 | 0.0000 | — | - | — | - |
| `rtf` | 986 | 0.954210 | 0.994851 | 0.0000 | — | - | — | - |
| `pkg_info` | 2,302 | 0.758302 | 0.536319 | 0.0000 | — | - | — | - |
| `shell` | 28,906 | 0.998954 | 0.995926 | 0.0070 | — | - | — | - |
| `html` | 71,397 | 0.998094 | 0.996390 | 0.0002 | — | - | — | - |
| `perl` | 9,351 | 0.999829 | 0.967338 | 0.0000 | — | - | — | - |
| `powershell` | 1,607 | 0.992871 | 0.994736 | 0.0415 | — | - | — | - |
| `macho` | 4,690 | 0.998190 | 0.986970 | 0.0462 | — | - | — | - |
| `php` | 71,863 | 0.994773 | 0.949994 | 0.0446 | — | - | — | - |
| `apk_android` | 780 | 0.669719 | 0.960497 | 0.0495 | — | - | — | - |
| `jar` | 4,838 | 0.988433 | 0.967984 | 0.0324 | — | - | — | - |
| `dmg` | 135 | 0.962832 | 0.959799 | 0.0000 | — | - | — | - |
| `go` | 34,119 | 0.911569 | 0.586361 | 0.0000 | — | - | — | - |
| `python_sdist` | 2,304 | 0.932412 | 0.926748 | 0.0299 | — | - | — | - |
| `msi` | 803 | 0.960333 | 0.992232 | 0.0089 | — | - | — | - |
| `vsix` | 1,068 | 0.961738 | 0.771862 | 0.0000 | — | - | — | - |
| `png` | 56,355 | 0.824069 | 0.152492 | 0.0000 | — | - | — | - |
| `java_class` | 186,992 | 0.822919 | 0.359212 | 0.0000 | — | - | — | - |
| `csharp` | 11,225 | 0.925360 | 0.616990 | 0.0000 | — | - | — | - |
| `javascript` | 250,763 | 0.993821 | 0.966083 | 0.0055 | — | - | — | - |
| `pe` | 229,262 | 0.994902 | 0.999191 | 0.4075 | 0.9982 | -0.003298 | 0.9983 | +0.000891 |
| `tar` | 22,155 | 0.985396 | 0.969474 | 0.0761 | — | - | — | - |
| `python_bytecode` | 126,396 | 0.906285 | 0.520491 | 0.0000 | — | - | — | - |
| `zip` | 33,495 | 0.905726 | 0.938378 | 0.2627 | — | - | — | - |
| `crx` | 2,159 | 0.969949 | 0.873954 | 0.0000 | — | - | — | - |
| `python` | 87,081 | 0.991585 | 0.896822 | 0.0000 | — | - | — | - |
| `npm` | 89,587 | 0.980726 | 0.922122 | 0.0295 | — | - | — | - |
| `makefile` | 7,465 | 0.938776 | 0.505287 | 0.0000 | — | - | — | - |
| `rust` | 46,225 | 0.975818 | 0.458419 | 0.0000 | — | - | — | - |
| `jpeg` | 5,221 | 0.837910 | 0.396984 | 0.0000 | — | - | — | - |
| `github_actions` | 2,882 | 0.990161 | 0.599078 | 0.0000 | — | - | — | - |
| `whl` | 10,952 | 0.974344 | 0.851736 | 0.0000 | — | - | — | - |
| `xml` | 43,402 | 0.975685 | 0.539808 | 0.0000 | — | - | — | - |
| `c` | 202,720 | 0.939569 | 0.515271 | 0.0011 | — | - | — | - |
| `text` | 68,933 | 0.798619 | 0.175170 | 0.0000 | — | - | — | - |
| `go_module` | 12,770 | 0.971850 | 0.730382 | 0.0000 | — | - | — | - |
| `markdown` | 28,930 | 0.885565 | 0.231461 | 0.0000 | — | - | — | - |
| `jsp` | 71 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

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
