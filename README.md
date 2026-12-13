# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 74 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 70 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 7,349,534-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 7,350,650-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **1,250/100M** (**L5**) as the default false-positive rate (**84.32% recall**, 1,286/100M observed across covered file types on locked test).

Select an operating point with a relative preset (`-0`..`-9` / `level=0..9`, default `-5`) or an exact budget (`--fpr N` / `fpr=N`, per 100M benign files). For the full `L0`–`L9` table, `--fpr` reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (74), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Per-filetype performance

Frozen routing policies on locked test at **FPR 1250** (L5 default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR 1250 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`applescript`](filetypes/applescript/README.md) | 26 / 192 | 1.000000 | 1.000000 | 1.000000 | 100.00% | — |
| [`dex`](filetypes/dex/README.md) | 84 / 111 | 0.999718 | 0.999785 | 0.988235 | 100.00% | — |
| [`kotlin`](filetypes/kotlin/README.md) | 3,254 / 12,489 | 0.999898 | 0.999968 | 0.997691 | 99.60% | — |
| [`elf`](filetypes/elf/README.md) | 25,494 / 165,380 | 0.999959 | 0.999992 | 0.995667 | 99.14% | PR +0.006659 / ROC +0.006692 |
| [`ooxml`](filetypes/ooxml/README.md) | 8,519 / 1,055 | 0.999953 | 0.999624 | 0.993329 | 98.76% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,485 / 4,224 | 0.999913 | 0.999520 | 0.990912 | 98.20% | PR +0.006613 / ROC +0.008320 |
| [`gem`](filetypes/gem/README.md) | 314 / 16,681 | 0.994641 | 0.999151 | 0.990354 | 98.09% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,667 / 3,510 | 0.999913 | 0.999724 | 0.989585 | 97.98% | — |
| [`dmg`](filetypes/dmg/README.md) | 44 / 106 | 0.989003 | 0.993997 | 0.934783 | 97.73% | — |
| [`batch`](filetypes/batch/README.md) | 22,496 / 2,461 | 0.999991 | 0.999918 | 0.988262 | 97.68% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,695 / 205,644 | 0.999443 | 0.999993 | 0.986244 | 97.29% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 2,326 | 0.995872 | 0.999846 | 0.984848 | 97.01% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,923 / 843 | 0.999417 | 0.998653 | 0.976880 | 95.58% | — |
| [`cab`](filetypes/cab/README.md) | 146 / 49 | 1.000000 | 1.000000 | 0.975439 | 95.21% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,374 / 144,980 | 0.998758 | 0.999832 | 0.974283 | 95.12% | — |
| [`lnk`](filetypes/lnk/README.md) | 577 / 159 | 0.999516 | 0.998256 | 0.973357 | 94.97% | — |
| [`java`](filetypes/java/README.md) | 375 / 36,498 | 0.998048 | 0.999977 | 0.972603 | 94.67% | — |
| [`rtf`](filetypes/rtf/README.md) | 880 / 144 | 0.999982 | 0.999890 | 0.970760 | 94.32% | — |
| [`html`](filetypes/html/README.md) | 12,085 / 113,223 | 0.998832 | 0.999712 | 0.966970 | 93.63% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 209 / 10,396 | 0.998070 | 0.999959 | 0.962779 | 92.82% | — |
| [`shell`](filetypes/shell/README.md) | 2,362 / 130,746 | 0.995768 | 0.999866 | 0.959278 | 92.25% | — |
| [`lua`](filetypes/lua/README.md) | 31 / 5,261 | 0.938577 | 0.997725 | 0.848485 | 90.32% | — |
| [`powershell`](filetypes/powershell/README.md) | 893 / 4,360 | 0.997018 | 0.999270 | 0.944641 | 89.81% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,075 / 87,342 | 0.997982 | 0.999966 | 0.938796 | 88.47% | — |
| [`macho`](filetypes/macho/README.md) | 753 / 13,547 | 0.996240 | 0.999757 | 0.935689 | 87.92% | — |
| [`json`](filetypes/json/README.md) | 146 / 109,729 | 0.994459 | 0.999981 | 0.934307 | 87.67% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 841 / 189 | 0.995136 | 0.984077 | 0.923664 | 86.33% | — |
| [`pe`](filetypes/pe/README.md) | 212,360 / 59,443 | 0.999975 | 0.999913 | 0.922193 | 85.56% | PR +0.001675 / ROC +0.001713 |
| [`jar`](filetypes/jar/README.md) | 591 / 6,249 | 0.992382 | 0.999020 | 0.918721 | 85.11% | — |
| [`perl`](filetypes/perl/README.md) | 49 / 12,466 | 0.987657 | 0.999943 | 0.911111 | 83.67% | — |
| [`7z`](filetypes/7z/README.md) | 1,153 / 115 | 0.998536 | 0.988084 | 0.908747 | 83.35% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 202 / 149,573 | 0.949360 | 0.999652 | 0.903226 | 83.17% | — |
| [`png`](filetypes/png/README.md) | 1,041 / 66,771 | 0.992351 | 0.999839 | 0.893843 | 80.88% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 461 / 2,950 | 0.939962 | 0.953501 | 0.886473 | 79.61% | — |
| [`php`](filetypes/php/README.md) | 719 / 140,514 | 0.991217 | 0.999941 | 0.871674 | 77.47% | — |
| [`msi`](filetypes/msi/README.md) | 669 / 132 | 0.993558 | 0.964941 | 0.868977 | 76.83% | — |
| [`vsix`](filetypes/vsix/README.md) | 30 / 1,090 | 0.912262 | 0.978746 | 0.867925 | 76.67% | — |
| [`tar`](filetypes/tar/README.md) | 3,135 / 30,291 | 0.987236 | 0.997937 | 0.861187 | 75.69% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,258 / 53 | 0.997622 | 0.946516 | 0.842299 | 72.81% | — |
| [`zip`](filetypes/zip/README.md) | 14,854 / 21,886 | 0.996350 | 0.997305 | 0.794498 | 65.91% | — |
| [`makefile`](filetypes/makefile/README.md) | 35 / 15,546 | 0.891785 | 0.999509 | 0.771930 | 62.86% | — |
| [`npm`](filetypes/npm/README.md) | 3,865 / 151,608 | 0.960200 | 0.995482 | 0.747367 | 59.66% | — |
| [`nupkg`](filetypes/nupkg/README.md) | 36 / 9,133 | 0.774455 | 0.994623 | 0.736842 | 58.33% | — |
| [`csharp`](filetypes/csharp/README.md) | 364 / 18,284 | 0.986839 | 0.999725 | 0.729494 | 57.42% | — |
| [`xml`](filetypes/xml/README.md) | 324 / 54,533 | 0.858040 | 0.986341 | 0.697856 | 55.25% | — |
| [`go_module`](filetypes/go_module/README.md) | 285 / 33,565 | 0.896063 | 0.991421 | 0.672769 | 51.58% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,669 / 2,190,677 | 0.992024 | 0.999927 | 0.673446 | 50.79% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 119 / 6,698 | 0.801788 | 0.992351 | 0.609195 | 44.54% | — |
| [`whl`](filetypes/whl/README.md) | 598 / 15,784 | 0.930444 | 0.988694 | 0.593897 | 42.31% | — |
| [`c`](filetypes/c/README.md) | 1,886 / 296,579 | 0.908083 | 0.998175 | 0.587266 | 41.57% | — |
| [`crx`](filetypes/crx/README.md) | 244 / 2,366 | 0.935641 | 0.988900 | 0.560472 | 38.93% | — |
| [`python`](filetypes/python/README.md) | 1,541 / 353,765 | 0.940877 | 0.999461 | 0.495136 | 33.03% | — |
| [`text`](filetypes/text/README.md) | 1,304 / 192,025 | 0.930504 | 0.998940 | 0.461720 | 30.06% | — |
| [`rust`](filetypes/rust/README.md) | 75 / 232,930 | 0.766193 | 0.999860 | 0.295455 | 17.33% | — |
| [`markdown`](filetypes/markdown/README.md) | 33 / 212,924 | 0.361039 | 0.997423 | 0.166667 | 9.09% | — |
| [`go`](filetypes/go/README.md) | 581 / 513,110 | 0.878711 | 0.999651 | 0.131833 | 7.06% | — |
| [`asp`](filetypes/asp/README.md) | 47 / 31 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 47 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **6,247,172** | **0.9409** | **0.9993** | **0.6616** | **54.7%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Recall by FPR

<img src="recall_curve.svg" alt="Corpus-weighted recall by FPR" height="300" />

Corpus-weighted ensemble recall alongside the `general` single-model baseline and `filetypes/elf`. The dashed line marks **FPR 1250**.

## Provenance

Calibration snapshot `12032830644`, score-table `637c7cea241a`, model-set `82d11ba1d201`. 1 general, 14 filegroup, 74 filetype routes.

## Limits

- FPR budgets are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
