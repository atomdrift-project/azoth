# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 74 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 70 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 8,395,935-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 8,394,960-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **FPR500** (**S5**) as the default false-positive-rate level (**84.14% recall**, 576/100M observed across covered file types on locked test).

Select an operating point with a sensitivity level (`-0`..`-9` / `level=0..9`, default `-5`) or a false-positive-rate level (`--fpr N` / `fpr=N`, per 100M benign files). For the full `S0`–`S9` table, the false-positive-rate reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (74), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Sensitivity and false-positive rate

Higher sensitivity catches more malware and flags more benign files. The curve plots locked-test recall against the measured false-positive rate (population-weighted across covered file types); the dashed line shows the dev calibration target. Targets are fit on dev, not guaranteed in production—choose a level from the measured rate. The full `S0`–`S9` table, exact `--fpr` cuts, 95% intervals, and calibration diagnostics are in [LEVELS.md](LEVELS.md).

<img src="recall_curve.svg" alt="Recall vs. measured false-positive rate across sensitivity levels S0–S9" width="100%" />

## Per-filetype performance

Frozen routing policies on locked test at **FPR500** (S5, the default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR500 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`applescript`](filetypes/applescript/README.md) | 27 / 203 | 1.000000 | 1.000000 | 1.000000 | 100.00% | — |
| [`kotlin`](filetypes/kotlin/README.md) | 3,254 / 13,500 | 0.999780 | 0.999843 | 0.998615 | 99.72% | — |
| [`elf`](filetypes/elf/README.md) | 25,657 / 178,856 | 0.999942 | 0.999986 | 0.994474 | 98.90% | PR +0.006642 / ROC +0.006686 |
| [`dex`](filetypes/dex/README.md) | 87 / 128 | 0.999480 | 0.999641 | 0.982857 | 98.85% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 2,299 | 0.998964 | 0.999968 | 0.992481 | 98.51% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,521 / 1,150 | 0.999980 | 0.999853 | 0.990762 | 98.17% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,486 / 4,498 | 0.999906 | 0.999503 | 0.989052 | 97.83% | PR +0.006606 / ROC +0.008303 |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,691 / 3,826 | 0.999917 | 0.999757 | 0.988027 | 97.64% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 209 / 13,811 | 0.999977 | 1.000000 | 0.987893 | 97.61% | — |
| [`batch`](filetypes/batch/README.md) | 22,534 / 3,157 | 0.999988 | 0.999914 | 0.984177 | 96.88% | — |
| [`gem`](filetypes/gem/README.md) | 316 / 16,948 | 0.994780 | 0.999694 | 0.979066 | 96.20% | — |
| [`html`](filetypes/html/README.md) | 12,086 / 126,098 | 0.999470 | 0.999905 | 0.971844 | 94.53% | — |
| [`rtf`](filetypes/rtf/README.md) | 880 / 150 | 0.999987 | 0.999924 | 0.970760 | 94.32% | — |
| [`lua`](filetypes/lua/README.md) | 34 / 5,883 | 0.951735 | 0.993496 | 0.927536 | 94.12% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,940 / 903 | 0.999561 | 0.999030 | 0.969198 | 94.07% | — |
| [`dmg`](filetypes/dmg/README.md) | 44 / 106 | 0.986487 | 0.992710 | 0.953488 | 93.18% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,369 / 161,891 | 0.998867 | 0.999992 | 0.961334 | 92.62% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,725 / 207,181 | 0.999459 | 0.999993 | 0.951368 | 90.72% | — |
| [`7z`](filetypes/7z/README.md) | 1,159 / 139 | 0.999473 | 0.995953 | 0.945934 | 89.82% | — |
| [`json`](filetypes/json/README.md) | 148 / 133,188 | 0.991120 | 0.999862 | 0.935714 | 88.51% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,077 / 136,847 | 0.998503 | 0.999985 | 0.937870 | 88.30% | — |
| [`lnk`](filetypes/lnk/README.md) | 579 / 159 | 0.999385 | 0.997730 | 0.933702 | 87.56% | — |
| [`pe`](filetypes/pe/README.md) | 214,870 / 63,545 | 0.999970 | 0.999899 | 0.913713 | 84.11% | PR +0.001670 / ROC +0.001699 |
| [`tar`](filetypes/tar/README.md) | 3,107 / 37,438 | 0.991603 | 0.999111 | 0.909314 | 83.59% | — |
| [`shell`](filetypes/shell/README.md) | 2,376 / 157,899 | 0.995356 | 0.999872 | 0.909842 | 83.46% | — |
| [`vsix`](filetypes/vsix/README.md) | 30 / 1,097 | 0.915901 | 0.981465 | 0.909091 | 83.33% | — |
| [`msi`](filetypes/msi/README.md) | 654 / 132 | 0.990431 | 0.949918 | 0.903604 | 82.42% | — |
| [`macho`](filetypes/macho/README.md) | 780 / 15,673 | 0.996349 | 0.999788 | 0.901408 | 82.05% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 220 / 162,938 | 0.968237 | 0.999173 | 0.897756 | 81.82% | — |
| [`png`](filetypes/png/README.md) | 1,045 / 72,754 | 0.993229 | 0.999883 | 0.895459 | 81.15% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 468 / 3,075 | 0.988313 | 0.996319 | 0.893617 | 80.77% | — |
| [`powershell`](filetypes/powershell/README.md) | 915 / 15,006 | 0.996436 | 0.999739 | 0.893591 | 80.77% | — |
| [`php`](filetypes/php/README.md) | 737 / 267,124 | 0.982130 | 0.999932 | 0.878234 | 78.29% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,749 / 2,431,967 | 0.973690 | 0.999696 | 0.862167 | 75.82% | — |
| [`npm`](filetypes/npm/README.md) | 3,972 / 162,825 | 0.979960 | 0.997906 | 0.851236 | 74.12% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,258 / 59 | 0.997805 | 0.956266 | 0.850617 | 74.01% | — |
| [`nupkg`](filetypes/nupkg/README.md) | 36 / 11,335 | 0.947052 | 0.999794 | 0.819672 | 69.44% | — |
| [`jar`](filetypes/jar/README.md) | 615 / 6,540 | 0.989224 | 0.998510 | 0.811594 | 68.29% | — |
| [`makefile`](filetypes/makefile/README.md) | 34 / 17,796 | 0.791179 | 0.998157 | 0.793103 | 67.65% | — |
| [`perl`](filetypes/perl/README.md) | 49 / 18,030 | 0.983907 | 0.999928 | 0.804878 | 67.35% | — |
| [`go_module`](filetypes/go_module/README.md) | 325 / 45,084 | 0.963900 | 0.997934 | 0.800000 | 67.08% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 851 / 225 | 0.995548 | 0.985776 | 0.800562 | 66.98% | — |
| [`whl`](filetypes/whl/README.md) | 618 / 18,609 | 0.949821 | 0.992906 | 0.799224 | 66.67% | — |
| [`rust`](filetypes/rust/README.md) | 95 / 271,107 | 0.925921 | 0.999939 | 0.792453 | 66.32% | — |
| [`csharp`](filetypes/csharp/README.md) | 364 / 21,231 | 0.991867 | 0.999860 | 0.786667 | 64.84% | — |
| [`python`](filetypes/python/README.md) | 1,565 / 461,944 | 0.975197 | 0.999781 | 0.769170 | 62.49% | — |
| [`zip`](filetypes/zip/README.md) | 14,913 / 25,134 | 0.998537 | 0.999108 | 0.743820 | 59.22% | — |
| [`c`](filetypes/c/README.md) | 1,912 / 319,578 | 0.971389 | 0.999684 | 0.734788 | 58.11% | — |
| [`java`](filetypes/java/README.md) | 379 / 46,476 | 0.998130 | 0.999983 | 0.663139 | 49.60% | — |
| [`go`](filetypes/go/README.md) | 582 / 579,382 | 0.993702 | 0.999993 | 0.654335 | 48.63% | — |
| [`crx`](filetypes/crx/README.md) | 248 / 2,600 | 0.925263 | 0.984518 | 0.648649 | 48.39% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 120 / 7,722 | 0.821161 | 0.995190 | 0.576471 | 40.83% | — |
| [`xml`](filetypes/xml/README.md) | 332 / 58,878 | 0.860043 | 0.989633 | 0.433962 | 27.71% | — |
| [`text`](filetypes/text/README.md) | 1,310 / 230,708 | 0.929820 | 0.999170 | 0.292778 | 17.18% | — |
| [`markdown`](filetypes/markdown/README.md) | 34 / 260,460 | 0.353114 | 0.997574 | 0.256410 | 14.71% | — |
| [`cab`](filetypes/cab/README.md) | 170 / 54 | 0.999791 | 0.999346 | 0.181818 | 10.00% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 55 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| [`asp`](filetypes/asp/README.md) | 46 / 35 | 0.999537 | 0.999379 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **7,193,151** | **0.9543** | **0.9995** | **0.8045** | **70.2%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Provenance

Calibration snapshot `12322538073`, score-table `bafdc150adc1`, model-set `f90538acfaed`. 1 general, 14 filegroup, 74 filetype routes.

## Limits

- False-positive-rate levels are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
