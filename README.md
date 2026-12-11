# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 73 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 69 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 6,466,759-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 6,469,101-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **500/100M** (**L5**) as the default false-positive rate (**78.60% recall**, 739/100M observed across covered file types on locked test).

Select an operating point with a relative preset (`-0`..`-9` / `level=0..9`, default `-5`) or an exact budget (`--fpr N` / `fpr=N`, per 100M benign files). For the full `L0`–`L9` table, `--fpr` reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (73), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Per-filetype performance

Frozen routing policies on locked test at **FPR 500** (L5 default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR 500 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`elf`](filetypes/elf/README.md) | 25,280 / 150,417 | 0.999951 | 0.999989 | 0.995251 | 99.06% | PR +0.006651 / ROC +0.006689 |
| [`batch`](filetypes/batch/README.md) | 22,463 / 2,171 | 0.999992 | 0.999913 | 0.989269 | 97.88% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,484 / 4,092 | 0.999908 | 0.999468 | 0.987070 | 97.45% | PR +0.006608 / ROC +0.008268 |
| [`dmg`](filetypes/dmg/README.md) | 39 / 105 | 0.990776 | 0.995849 | 0.950000 | 97.44% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,654 / 3,424 | 0.999919 | 0.999737 | 0.984366 | 96.92% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,517 / 1,033 | 0.999923 | 0.999369 | 0.968824 | 93.95% | — |
| [`java`](filetypes/java/README.md) | 375 / 31,529 | 0.997947 | 0.999973 | 0.966942 | 93.60% | — |
| [`lua`](filetypes/lua/README.md) | 31 / 4,646 | 0.936519 | 0.978844 | 0.892308 | 93.55% | — |
| [`gem`](filetypes/gem/README.md) | 313 / 16,637 | 0.995529 | 0.999688 | 0.958403 | 92.01% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,900 / 753 | 0.999268 | 0.998124 | 0.957808 | 92.00% | — |
| [`powershell`](filetypes/powershell/README.md) | 862 / 3,817 | 0.996103 | 0.998983 | 0.952208 | 91.30% | — |
| [`kotlin`](filetypes/kotlin/README.md) | 3,254 / 10,765 | 0.999751 | 0.999763 | 0.950830 | 90.63% | — |
| [`dex`](filetypes/dex/README.md) | 74 / 98 | 0.994489 | 0.996139 | 0.943662 | 90.54% | — |
| [`json`](filetypes/json/README.md) | 145 / 89,176 | 0.998558 | 0.999998 | 0.937729 | 88.28% | — |
| [`rtf`](filetypes/rtf/README.md) | 880 / 129 | 0.997966 | 0.991984 | 0.928789 | 86.70% | — |
| [`html`](filetypes/html/README.md) | 12,080 / 99,603 | 0.998278 | 0.999541 | 0.913823 | 84.14% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,374 / 119,673 | 0.998220 | 0.999879 | 0.904459 | 82.68% | — |
| [`shell`](filetypes/shell/README.md) | 2,347 / 111,689 | 0.995653 | 0.999805 | 0.903783 | 82.45% | — |
| [`vsix`](filetypes/vsix/README.md) | 33 / 1,086 | 0.951409 | 0.994643 | 0.900000 | 81.82% | — |
| [`jar`](filetypes/jar/README.md) | 585 / 5,905 | 0.989293 | 0.998487 | 0.888046 | 80.00% | — |
| [`macho`](filetypes/macho/README.md) | 725 / 11,762 | 0.994522 | 0.999593 | 0.888037 | 79.86% | — |
| [`pe`](filetypes/pe/README.md) | 209,181 / 44,889 | 0.999964 | 0.999835 | 0.885112 | 79.39% | PR +0.001664 / ROC +0.001635 |
| [`png`](filetypes/png/README.md) | 1,040 / 64,020 | 0.991324 | 0.999793 | 0.848283 | 73.65% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 462 / 2,887 | 0.941158 | 0.957062 | 0.843554 | 72.94% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,258 / 51 | 0.997902 | 0.951097 | 0.841233 | 72.66% | — |
| [`msi`](filetypes/msi/README.md) | 669 / 132 | 0.993129 | 0.962795 | 0.821145 | 69.66% | — |
| [`perl`](filetypes/perl/README.md) | 49 / 11,272 | 0.986515 | 0.999922 | 0.819277 | 69.39% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,589 / 1,871,085 | 0.994061 | 0.999935 | 0.816200 | 68.97% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 808 / 165 | 0.995288 | 0.981346 | 0.812317 | 68.56% | — |
| [`lnk`](filetypes/lnk/README.md) | 572 / 158 | 0.999639 | 0.998650 | 0.780384 | 63.99% | — |
| [`makefile`](filetypes/makefile/README.md) | 33 / 13,465 | 0.906396 | 0.999527 | 0.763636 | 63.64% | — |
| [`7z`](filetypes/7z/README.md) | 1,144 / 94 | 0.999088 | 0.988725 | 0.770553 | 62.67% | — |
| [`python`](filetypes/python/README.md) | 1,534 / 321,542 | 0.943721 | 0.998930 | 0.717328 | 56.00% | — |
| [`zip`](filetypes/zip/README.md) | 14,689 / 19,845 | 0.996523 | 0.997235 | 0.679610 | 51.47% | — |
| [`tar`](filetypes/tar/README.md) | 3,115 / 27,372 | 0.987229 | 0.997869 | 0.662516 | 49.53% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 119 / 6,448 | 0.806599 | 0.993613 | 0.596491 | 42.86% | — |
| [`whl`](filetypes/whl/README.md) | 611 / 15,268 | 0.947166 | 0.989996 | 0.591484 | 42.06% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 187 / 133,825 | 0.964256 | 0.995873 | 0.507937 | 34.22% | — |
| [`npm`](filetypes/npm/README.md) | 4,457 / 130,573 | 0.932545 | 0.991537 | 0.498315 | 33.18% | — |
| [`c`](filetypes/c/README.md) | 1,883 / 273,156 | 0.918283 | 0.998488 | 0.465363 | 30.32% | — |
| [`go`](filetypes/go/README.md) | 577 / 419,231 | 0.915498 | 0.999573 | 0.444145 | 28.60% | — |
| [`csharp`](filetypes/csharp/README.md) | 363 / 15,776 | 0.985724 | 0.999682 | 0.435345 | 27.82% | — |
| [`xml`](filetypes/xml/README.md) | 313 / 48,078 | 0.868293 | 0.991295 | 0.390746 | 24.28% | — |
| [`cab`](filetypes/cab/README.md) | 135 / 33 | 1.000000 | 1.000000 | 0.353659 | 21.48% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,686 / 203,940 | 0.999514 | 0.999994 | 0.351100 | 21.29% | — |
| [`markdown`](filetypes/markdown/README.md) | 33 / 171,049 | 0.331762 | 0.991607 | 0.307692 | 18.18% | — |
| [`text`](filetypes/text/README.md) | 1,299 / 163,660 | 0.934495 | 0.999042 | 0.300457 | 17.71% | — |
| [`go_module`](filetypes/go_module/README.md) | 274 / 17,425 | 0.945040 | 0.993100 | 0.265823 | 15.33% | — |
| [`php`](filetypes/php/README.md) | 715 / 124,092 | 0.991692 | 0.999933 | 0.169014 | 9.23% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 2,309 | 0.989073 | 0.999470 | 0.112676 | 5.97% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 209 / 9,540 | 0.994946 | 0.999884 | 0.100000 | 5.26% | — |
| [`rust`](filetypes/rust/README.md) | 75 / 224,850 | 0.692724 | 0.999793 | 0.026316 | 1.33% | — |
| [`crx`](filetypes/crx/README.md) | 243 / 2,365 | 0.923767 | 0.987985 | 0.008197 | 0.41% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 43 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,075 / 84,248 | 0.998559 | 0.999979 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **5,472,321** | **0.9431** | **0.9989** | **0.6501** | **53.5%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Recall by FPR

<img src="recall_curve.svg" alt="Corpus-weighted recall by FPR" height="300" />

Corpus-weighted ensemble recall alongside the `general` single-model baseline and `filetypes/elf`. The dashed line marks **FPR 500**.

## Provenance

Calibration snapshot `11899786282`, score-table `373d013ff6d1`, model-set `aa1a8982e83e`. 1 general, 14 filegroup, 73 filetype routes.

## Limits

- FPR budgets are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
