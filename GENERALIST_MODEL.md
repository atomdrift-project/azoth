# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 2513546 | 0.974363 | 0.935120 | 0.5488 | 0.9969 | -0.022537 | 0.9971 | -0.061980 |
| `kotlin` | 10,135 | 0.993439 | 0.984585 | 0.0031 | — | - | — | - |
| `elf` | 131,711 | 0.999819 | 0.999552 | 0.8209 | 0.9887 | +0.011119 | 0.9902 | +0.009352 |
| `pdf` | 26,017 | 0.955151 | 0.992700 | 0.7482 | 0.9878 | -0.032649 | 0.9901 | +0.002600 |
| `ole_doc` | 13,886 | 0.971139 | 0.992779 | 0.4852 | — | - | — | - |
| `batch` | 23,423 | 0.836662 | 0.986817 | 0.0003 | — | - | — | - |
| `package.json` | 10,745 | 0.999344 | 0.999255 | 0.0000 | — | - | — | - |
| `7z` | 1,183 | 0.987909 | 0.999361 | 0.5833 | — | - | — | - |
| `lnk` | 700 | 0.877521 | 0.971046 | 0.0000 | — | - | — | - |
| `gem` | 16,715 | 0.675486 | 0.591726 | 0.0000 | — | - | — | - |
| `static-lib` | 1,979 | 0.959299 | 0.718264 | 0.0000 | — | - | — | - |
| `ooxml` | 9,224 | 0.584012 | 0.956749 | 0.1864 | — | - | — | - |
| `java_class` | 187,072 | 0.880883 | 0.322243 | 0.0000 | — | - | — | - |
| `vbs` | 2,459 | 0.986845 | 0.996348 | 0.0201 | — | - | — | - |
| `ruby` | 26,946 | 0.872643 | 0.311129 | 0.0000 | — | - | — | - |
| `json` | 41,504 | 0.999643 | 0.990997 | 0.0000 | — | - | — | - |
| `java` | 24,102 | 0.973948 | 0.489308 | 0.0000 | — | - | — | - |
| `shell` | 29,672 | 0.998970 | 0.996422 | 0.0771 | — | - | — | - |
| `dmg` | 139 | 0.974615 | 0.971914 | 0.0976 | — | - | — | - |
| `rtf` | 986 | 0.984255 | 0.998140 | 0.0000 | — | - | — | - |
| `macho` | 5,082 | 0.998392 | 0.989916 | 0.1618 | — | - | — | - |
| `powershell` | 1,689 | 0.993365 | 0.994721 | 0.1026 | — | - | — | - |
| `pkg_info` | 2,377 | 0.710914 | 0.374561 | 0.0000 | — | - | — | - |
| `javascript` | 251,516 | 0.993812 | 0.964329 | 0.0975 | — | - | — | - |
| `msi` | 803 | 0.962647 | 0.992748 | 0.0119 | — | - | — | - |
| `jar` | 5,005 | 0.989014 | 0.970089 | 0.0611 | — | - | — | - |
| `html` | 76,795 | 0.998692 | 0.996966 | 0.1064 | — | - | — | - |
| `php` | 71,990 | 0.996983 | 0.951812 | 0.1954 | — | - | — | - |
| `perl` | 9,437 | 0.999830 | 0.970042 | 0.0000 | — | - | — | - |
| `pe` | 233,844 | 0.995987 | 0.999357 | 0.6672 | 0.9982 | -0.002213 | 0.9983 | +0.001057 |
| `vsix` | 1,087 | 0.978892 | 0.866969 | 0.0000 | — | - | — | - |
| `png` | 57,426 | 0.927575 | 0.185733 | 0.0000 | — | - | — | - |
| `python_sdist` | 2,857 | 0.937963 | 0.932802 | 0.1847 | — | - | — | - |
| `apk_android` | 819 | 0.689952 | 0.966987 | 0.0315 | — | - | — | - |
| `csharp` | 11,238 | 0.964104 | 0.646382 | 0.0000 | — | - | — | - |
| `dos_com` | 1,288 | 0.927502 | 0.997988 | 0.0618 | — | - | — | - |
| `python_bytecode` | 128,376 | 0.962042 | 0.756156 | 0.0000 | — | - | — | - |
| `tar` | 24,588 | 0.986691 | 0.973903 | 0.4245 | — | - | — | - |
| `python` | 87,490 | 0.990905 | 0.898873 | 0.0108 | — | - | — | - |
| `zip` | 32,773 | 0.903740 | 0.937991 | 0.2512 | — | - | — | - |
| `makefile` | 7,579 | 0.956607 | 0.593588 | 0.0000 | — | - | — | - |
| `rust` | 46,387 | 0.993616 | 0.583628 | 0.0000 | — | - | — | - |
| `npm` | 100,556 | 0.987938 | 0.945850 | 0.1524 | — | - | — | - |
| `xml` | 44,241 | 0.972742 | 0.540394 | 0.0000 | — | - | — | - |
| `crx` | 2,603 | 0.979321 | 0.880881 | 0.0000 | — | - | — | - |
| `go_module` | 16,249 | 0.975524 | 0.778587 | 0.0000 | — | - | — | - |
| `whl` | 13,770 | 0.985675 | 0.902959 | 0.0033 | — | - | — | - |
| `github_actions` | 2,903 | 0.971048 | 0.618098 | 0.0000 | — | - | — | - |
| `go` | 34,183 | 0.929232 | 0.573278 | 0.0000 | — | - | — | - |
| `c` | 203,155 | 0.957172 | 0.536024 | 0.0000 | — | - | — | - |
| `jpeg` | 5,224 | 0.829455 | 0.356363 | 0.0000 | — | - | — | - |
| `text` | 76,420 | 0.817577 | 0.179660 | 0.0000 | — | - | — | - |
| `markdown` | 29,046 | 0.907341 | 0.212564 | 0.0000 | — | - | — | - |
| `jsp` | 73 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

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
