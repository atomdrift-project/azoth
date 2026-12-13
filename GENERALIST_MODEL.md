# Azoth — Generalist Model

One LightGBM classifier trained on the entire labeled corpus, every supported filetype mixed together. The point of having a generalist is that some files don't fit any specialist's domain, and a single model across all of them establishes a floor.

The generalist alone is not what gets deployed. It is one route in the ensemble — see [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md). The numbers here are reported for transparency, and to line up directly against the "All files" row in EMBER 2024 (Joyce et al., *KDD'25*, Table 5).

## Per-filetype performance

Generalist model scored on each filetype's slice of the locked test partition (12.5% holdout, SHA256-deterministic, disjoint from training and dev calibration). EMBER columns reference Joyce et al.'s "All files → X" rows where they exist.

| File type | Files | ROC AUC | PR AUC | F1 | EMBER ROC (All files → X) | Δ ROC | EMBER PR | Δ PR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **all files** | 7350650 | 0.972894 | 0.910614 | 0.4209 | 0.9969 | -0.024006 | 0.9971 | -0.086486 |
| `applescript` | 218 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `dex` | 195 | 0.999356 | 0.999134 | 0.0000 | — | - | — | - |
| `kotlin` | 15,743 | 0.994068 | 0.977512 | 0.0012 | — | - | — | - |
| `elf` | 190,874 | 0.999833 | 0.999473 | 0.7744 | 0.9887 | +0.011133 | 0.9902 | +0.009273 |
| `ooxml` | 9,574 | 0.649767 | 0.946789 | 0.0000 | — | - | — | - |
| `pdf` | 26,709 | 0.956833 | 0.991646 | 0.0470 | 0.9878 | -0.030967 | 0.9901 | +0.001546 |
| `gem` | 16,995 | 0.672563 | 0.591049 | 0.0000 | — | - | — | - |
| `ole_doc` | 14,177 | 0.972514 | 0.992686 | 0.1577 | — | - | — | - |
| `dmg` | 150 | 0.974057 | 0.968405 | 0.0000 | — | - | — | - |
| `batch` | 24,957 | 0.824629 | 0.968847 | 0.0000 | — | - | — | - |
| `java_class` | 207,339 | 0.869517 | 0.344272 | 0.0000 | — | - | — | - |
| `static-lib` | 2,393 | 0.954794 | 0.703937 | 0.0000 | — | - | — | - |
| `vbs` | 2,766 | 0.988041 | 0.995610 | 0.0073 | — | - | — | - |
| `cab` | 195 | 1.000000 | 1.000000 | 0.2924 | — | - | — | - |
| `package.json` | 146,354 | 0.999319 | 0.996127 | 0.0000 | — | - | — | - |
| `lnk` | 736 | 0.883860 | 0.973263 | 0.0000 | — | - | — | - |
| `java` | 36,873 | 0.967244 | 0.420997 | 0.0000 | — | - | — | - |
| `rtf` | 1,024 | 0.987437 | 0.998042 | 0.0000 | — | - | — | - |
| `html` | 125,308 | 0.998592 | 0.996272 | 0.0176 | — | - | — | - |
| `pkg_info` | 10,605 | 0.563644 | 0.309048 | 0.0000 | — | - | — | - |
| `shell` | 133,108 | 0.998751 | 0.993641 | 0.0406 | — | - | — | - |
| `lua` | 5,292 | 0.999301 | 0.969060 | 0.0000 | — | - | — | - |
| `powershell` | 5,253 | 0.993305 | 0.989319 | 0.0460 | — | - | — | - |
| `ruby` | 88,417 | 0.779016 | 0.221362 | 0.0000 | — | - | — | - |
| `macho` | 14,300 | 0.999528 | 0.992884 | 0.0517 | — | - | — | - |
| `json` | 109,875 | 0.999096 | 0.976479 | 0.0000 | — | - | — | - |
| `apk_android` | 1,030 | 0.745771 | 0.944911 | 0.0142 | — | - | — | - |
| `pe` | 271,803 | 0.997518 | 0.999326 | 0.5572 | 0.9982 | -0.000682 | 0.9983 | +0.001026 |
| `jar` | 6,840 | 0.987677 | 0.967274 | 0.0300 | — | - | — | - |
| `perl` | 12,515 | 0.999843 | 0.966994 | 0.0000 | — | - | — | - |
| `7z` | 1,268 | 0.986323 | 0.998709 | 0.4948 | — | - | — | - |
| `python_bytecode` | 149,775 | 0.974935 | 0.845104 | 0.0000 | — | - | — | - |
| `png` | 67,812 | 0.925580 | 0.162365 | 0.0000 | — | - | — | - |
| `python_sdist` | 3,411 | 0.935787 | 0.929115 | 0.0911 | — | - | — | - |
| `php` | 141,233 | 0.996304 | 0.944896 | 0.0435 | — | - | — | - |
| `msi` | 801 | 0.961640 | 0.992531 | 0.0060 | — | - | — | - |
| `vsix` | 1,120 | 0.960826 | 0.834955 | 0.0000 | — | - | — | - |
| `tar` | 33,426 | 0.987122 | 0.969142 | 0.2990 | — | - | — | - |
| `dos_com` | 1,311 | 0.928135 | 0.996874 | 0.0000 | — | - | — | - |
| `zip` | 36,740 | 0.906592 | 0.936169 | 0.2059 | — | - | — | - |
| `makefile` | 15,581 | 0.929376 | 0.584389 | 0.0000 | — | - | — | - |
| `npm` | 155,473 | 0.985280 | 0.927537 | 0.1040 | — | - | — | - |
| `nupkg` | 9,169 | 0.750228 | 0.496150 | 0.0000 | — | - | — | - |
| `csharp` | 18,648 | 0.952976 | 0.577721 | 0.0000 | — | - | — | - |
| `xml` | 54,857 | 0.974004 | 0.586304 | 0.0000 | — | - | — | - |
| `go_module` | 33,850 | 0.966160 | 0.627758 | 0.0000 | — | - | — | - |
| `javascript` | 2,208,346 | 0.993867 | 0.925414 | 0.0251 | — | - | — | - |
| `jpeg` | 6,817 | 0.839829 | 0.350624 | 0.0000 | — | - | — | - |
| `whl` | 16,382 | 0.983789 | 0.889230 | 0.0000 | — | - | — | - |
| `c` | 298,465 | 0.938964 | 0.519931 | 0.0000 | — | - | — | - |
| `crx` | 2,610 | 0.979934 | 0.878124 | 0.0000 | — | - | — | - |
| `python` | 355,306 | 0.988722 | 0.878113 | 0.0000 | — | - | — | - |
| `text` | 193,329 | 0.805493 | 0.162843 | 0.0000 | — | - | — | - |
| `rust` | 233,005 | 0.993292 | 0.537137 | 0.0000 | — | - | — | - |
| `markdown` | 212,957 | 0.869704 | 0.221556 | 0.0000 | — | - | — | - |
| `go` | 513,691 | 0.913819 | 0.447042 | 0.0000 | — | - | — | - |
| `asp` | 78 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |
| `jsp` | 93 | 1.000000 | 1.000000 | 0.0000 | — | - | — | - |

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
