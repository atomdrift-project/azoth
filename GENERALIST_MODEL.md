# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 2555289 | 0.973372 | 0.933917 | 0.4553 | 0.9969 | -0.023528 | 0.9971 | -0.063183 |
| `kotlin` | 10,121 | 0.993386 | 0.984507 | 0.0012 | — | - | — | - |
| `elf` | 131,892 | 0.999820 | 0.999556 | 0.7946 | 0.9887 | +0.011120 | 0.9902 | +0.009356 |
| `pdf` | 26,018 | 0.955032 | 0.992677 | 0.0498 | 0.9878 | -0.032768 | 0.9901 | +0.002577 |
| `json` | 41,518 | 0.999641 | 0.990994 | 0.0000 | — | - | — | - |
| `batch` | 23,438 | 0.835193 | 0.986674 | 0.0000 | — | - | — | - |
| `7z` | 1,192 | 0.988003 | 0.999360 | 0.5229 | — | - | — | - |
| `package.json` | 10,749 | 0.999341 | 0.999254 | 0.0000 | — | - | — | - |
| `ole_doc` | 13,904 | 0.971175 | 0.992795 | 0.2710 | — | - | — | - |
| `gem` | 16,779 | 0.675648 | 0.593015 | 0.0000 | — | - | — | - |
| `ooxml` | 9,225 | 0.583898 | 0.956759 | 0.0000 | — | - | — | - |
| `java` | 24,105 | 0.973957 | 0.491009 | 0.0000 | — | - | — | - |
| `lnk` | 701 | 0.878440 | 0.971406 | 0.0000 | — | - | — | - |
| `vbs` | 2,462 | 0.986863 | 0.996360 | 0.0074 | — | - | — | - |
| `java_class` | 187,119 | 0.881083 | 0.323135 | 0.0000 | — | - | — | - |
| `dmg` | 143 | 0.973866 | 0.970162 | 0.0000 | — | - | — | - |
| `powershell` | 1,733 | 0.993075 | 0.994436 | 0.0700 | — | - | — | - |
| `rtf` | 986 | 0.984266 | 0.998142 | 0.0000 | — | - | — | - |
| `macho` | 5,201 | 0.998659 | 0.992757 | 0.1791 | — | - | — | - |
| `ruby` | 26,950 | 0.872500 | 0.310954 | 0.0000 | — | - | — | - |
| `shell` | 29,815 | 0.998970 | 0.996429 | 0.0456 | — | - | — | - |
| `javascript` | 251,716 | 0.993793 | 0.964259 | 0.0501 | — | - | — | - |
| `jar` | 5,049 | 0.988448 | 0.968594 | 0.0471 | — | - | — | - |
| `html` | 78,137 | 0.998676 | 0.996918 | 0.0376 | — | - | — | - |
| `php` | 72,026 | 0.996974 | 0.951858 | 0.1377 | — | - | — | - |
| `msi` | 802 | 0.962116 | 0.992680 | 0.0089 | — | - | — | - |
| `static-lib` | 1,967 | 0.959199 | 0.718463 | 0.0000 | — | - | — | - |
| `python_sdist` | 3,228 | 0.936079 | 0.930028 | 0.1179 | — | - | — | - |
| `png` | 57,456 | 0.927242 | 0.184723 | 0.0000 | — | - | — | - |
| `apk_android` | 843 | 0.697197 | 0.968838 | 0.0154 | — | - | — | - |
| `vsix` | 1,091 | 0.979078 | 0.860648 | 0.0000 | — | - | — | - |
| `perl` | 9,438 | 0.999830 | 0.970042 | 0.0000 | — | - | — | - |
| `dos_com` | 1,288 | 0.928057 | 0.998006 | 0.0111 | — | - | — | - |
| `pe` | 238,267 | 0.996060 | 0.999382 | 0.6019 | 0.9982 | -0.002140 | 0.9983 | +0.001082 |
| `python_bytecode` | 128,389 | 0.961992 | 0.755561 | 0.0000 | — | - | — | - |
| `tar` | 26,749 | 0.986025 | 0.971611 | 0.3628 | — | - | — | - |
| `makefile` | 7,596 | 0.957669 | 0.592311 | 0.0000 | — | - | — | - |
| `csharp` | 11,238 | 0.964042 | 0.645716 | 0.0000 | — | - | — | - |
| `zip` | 33,008 | 0.904216 | 0.938856 | 0.2215 | — | - | — | - |
| `python` | 87,530 | 0.990847 | 0.899410 | 0.0000 | — | - | — | - |
| `npm` | 120,834 | 0.982258 | 0.915066 | 0.1181 | — | - | — | - |
| `xml` | 44,223 | 0.971868 | 0.528469 | 0.0000 | — | - | — | - |
| `jpeg` | 5,228 | 0.829147 | 0.356171 | 0.0000 | — | - | — | - |
| `c` | 203,184 | 0.956920 | 0.535137 | 0.0000 | — | - | — | - |
| `whl` | 14,944 | 0.984751 | 0.898036 | 0.0000 | — | - | — | - |
| `crx` | 2,603 | 0.979795 | 0.881720 | 0.0000 | — | - | — | - |
| `pkg_info` | 2,381 | 0.710780 | 0.374696 | 0.0000 | — | - | — | - |
| `go_module` | 17,237 | 0.973578 | 0.735554 | 0.0000 | — | - | — | - |
| `go` | 34,194 | 0.928438 | 0.571686 | 0.0000 | — | - | — | - |
| `rust` | 46,415 | 0.993593 | 0.583623 | 0.0000 | — | - | — | - |
| `text` | 76,553 | 0.817766 | 0.182545 | 0.0000 | — | - | — | - |
| `markdown` | 29,054 | 0.905813 | 0.213509 | 0.0000 | — | - | — | - |
| `jsp` | 74 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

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
