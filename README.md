# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 74 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 70 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 7,812,106-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 7,812,123-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **FPR500** (**S5**) as the default false-positive-rate level (**80.83% recall**, 734/100M observed across covered file types on locked test).

Select an operating point with a sensitivity level (`-0`..`-9` / `level=0..9`, default `-5`) or a false-positive-rate level (`--fpr N` / `fpr=N`, per 100M benign files). For the full `S0`–`S9` table, the false-positive-rate reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (74), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Per-filetype performance

Frozen routing policies on locked test at **FPR500** (S5, the default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR500 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`applescript`](filetypes/applescript/README.md) | 26 / 194 | 1.000000 | 1.000000 | 0.981132 | 100.00% | — |
| [`dex`](filetypes/dex/README.md) | 85 / 114 | 0.999725 | 0.999794 | 0.988372 | 100.00% | — |
| [`kotlin`](filetypes/kotlin/README.md) | 3,254 / 13,185 | 0.999776 | 0.999862 | 0.998154 | 99.72% | — |
| [`elf`](filetypes/elf/README.md) | 25,637 / 171,888 | 0.999960 | 0.999992 | 0.997341 | 99.47% | PR +0.006660 / ROC +0.006692 |
| [`ooxml`](filetypes/ooxml/README.md) | 8,519 / 1,081 | 0.999961 | 0.999695 | 0.992672 | 98.59% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 209 / 11,241 | 1.000000 | 1.000000 | 0.992771 | 98.56% | — |
| [`gem`](filetypes/gem/README.md) | 316 / 16,702 | 0.996771 | 0.999822 | 0.987261 | 98.10% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,676 / 3,529 | 0.999920 | 0.999749 | 0.988682 | 97.78% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,486 / 4,307 | 0.999905 | 0.999476 | 0.987482 | 97.53% | PR +0.006605 / ROC +0.008276 |
| [`batch`](filetypes/batch/README.md) | 22,533 / 2,648 | 0.999991 | 0.999922 | 0.987417 | 97.51% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 2,319 | 0.997217 | 0.999910 | 0.969697 | 95.52% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,937 / 886 | 0.999504 | 0.998907 | 0.973259 | 94.89% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,077 / 88,830 | 0.998493 | 0.999978 | 0.971838 | 94.52% | — |
| [`rtf`](filetypes/rtf/README.md) | 880 / 148 | 0.999860 | 0.999182 | 0.970760 | 94.32% | — |
| [`dmg`](filetypes/dmg/README.md) | 44 / 106 | 0.988519 | 0.994425 | 0.942529 | 93.18% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,709 / 206,667 | 0.999291 | 0.999988 | 0.963928 | 93.04% | — |
| [`json`](filetypes/json/README.md) | 146 / 118,592 | 0.993939 | 0.999978 | 0.949640 | 90.41% | — |
| [`lua`](filetypes/lua/README.md) | 31 / 5,737 | 0.936892 | 0.973235 | 0.933333 | 90.32% | — |
| [`7z`](filetypes/7z/README.md) | 1,159 / 115 | 0.999617 | 0.996039 | 0.946364 | 89.82% | — |
| [`powershell`](filetypes/powershell/README.md) | 912 / 4,927 | 0.997412 | 0.999448 | 0.933333 | 87.50% | — |
| [`vsix`](filetypes/vsix/README.md) | 30 / 1,093 | 0.916219 | 0.980695 | 0.928571 | 86.67% | — |
| [`html`](filetypes/html/README.md) | 12,086 / 121,567 | 0.998955 | 0.999768 | 0.925409 | 86.12% | — |
| [`shell`](filetypes/shell/README.md) | 2,374 / 145,682 | 0.995483 | 0.999867 | 0.925062 | 86.06% | — |
| [`macho`](filetypes/macho/README.md) | 777 / 14,681 | 0.996075 | 0.999753 | 0.907941 | 83.14% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,375 / 156,697 | 0.997821 | 0.999897 | 0.905840 | 82.91% | — |
| [`pe`](filetypes/pe/README.md) | 214,815 / 60,695 | 0.999962 | 0.999868 | 0.906477 | 82.90% | PR +0.001662 / ROC +0.001668 |
| [`python_sdist`](filetypes/python_sdist/README.md) | 464 / 3,032 | 0.988688 | 0.996828 | 0.904368 | 82.54% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 207 / 153,580 | 0.951575 | 0.998957 | 0.885942 | 80.68% | — |
| [`java`](filetypes/java/README.md) | 378 / 42,388 | 0.998265 | 0.999983 | 0.883309 | 79.10% | — |
| [`lnk`](filetypes/lnk/README.md) | 579 / 159 | 0.999721 | 0.998968 | 0.878993 | 78.41% | — |
| [`msi`](filetypes/msi/README.md) | 669 / 132 | 0.989646 | 0.945333 | 0.878458 | 78.33% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 848 / 212 | 0.995396 | 0.985891 | 0.871693 | 77.71% | — |
| [`png`](filetypes/png/README.md) | 1,045 / 70,137 | 0.992851 | 0.999872 | 0.867352 | 76.65% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,258 / 57 | 0.996656 | 0.928688 | 0.847597 | 73.61% | — |
| [`jar`](filetypes/jar/README.md) | 604 / 6,447 | 0.987900 | 0.998222 | 0.843212 | 73.01% | — |
| [`tar`](filetypes/tar/README.md) | 3,149 / 30,946 | 0.987608 | 0.998067 | 0.826880 | 70.53% | — |
| [`perl`](filetypes/perl/README.md) | 49 / 12,825 | 0.986487 | 0.999936 | 0.819277 | 69.39% | — |
| [`makefile`](filetypes/makefile/README.md) | 34 / 17,139 | 0.790282 | 0.975398 | 0.754098 | 67.65% | — |
| [`zip`](filetypes/zip/README.md) | 14,914 / 22,339 | 0.997984 | 0.998603 | 0.786083 | 64.76% | — |
| [`npm`](filetypes/npm/README.md) | 3,892 / 159,176 | 0.961707 | 0.995814 | 0.760312 | 61.33% | — |
| [`nupkg`](filetypes/nupkg/README.md) | 36 / 9,136 | 0.986118 | 0.999942 | 0.736842 | 58.33% | — |
| [`c`](filetypes/c/README.md) | 1,899 / 309,135 | 0.959447 | 0.999507 | 0.687543 | 52.61% | — |
| [`python`](filetypes/python/README.md) | 1,549 / 398,717 | 0.962461 | 0.999645 | 0.666381 | 50.16% | — |
| [`go_module`](filetypes/go_module/README.md) | 318 / 42,728 | 0.883946 | 0.993134 | 0.663883 | 50.00% | — |
| [`whl`](filetypes/whl/README.md) | 602 / 16,905 | 0.950954 | 0.995470 | 0.639640 | 47.18% | — |
| [`crx`](filetypes/crx/README.md) | 245 / 2,602 | 0.925064 | 0.986099 | 0.571429 | 40.00% | — |
| [`xml`](filetypes/xml/README.md) | 326 / 56,131 | 0.850857 | 0.987945 | 0.570175 | 39.88% | — |
| [`go`](filetypes/go/README.md) | 581 / 561,358 | 0.961885 | 0.997720 | 0.530973 | 36.14% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 119 / 7,402 | 0.775985 | 0.992593 | 0.512500 | 34.45% | — |
| [`csharp`](filetypes/csharp/README.md) | 364 / 20,733 | 0.982269 | 0.999686 | 0.508197 | 34.07% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,717 / 2,340,718 | 0.986990 | 0.999893 | 0.443429 | 28.49% | — |
| [`text`](filetypes/text/README.md) | 1,307 / 214,266 | 0.927957 | 0.999088 | 0.291313 | 17.06% | — |
| [`cab`](filetypes/cab/README.md) | 156 / 52 | 1.000000 | 1.000000 | 0.175439 | 9.62% | — |
| [`rust`](filetypes/rust/README.md) | 75 / 240,308 | 0.773050 | 0.999894 | 0.026316 | 1.33% | — |
| [`php`](filetypes/php/README.md) | 721 / 143,845 | 0.990334 | 0.999930 | 0.005533 | 0.28% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 53 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| [`asp`](filetypes/asp/README.md) | 47 / 34 | 0.999557 | 0.999374 | 0.000000 | 0.00% | — |
| [`markdown`](filetypes/markdown/README.md) | 33 / 237,491 | 0.357525 | 0.997692 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **6,661,205** | **0.9487** | **0.9991** | **0.5776** | **46.2%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Recall by FPR

<img src="recall_curve.svg" alt="Corpus-weighted recall by FPR" height="300" />

Corpus-weighted ensemble recall alongside the `general` single-model baseline and `filetypes/elf`. The dashed line marks **FPR500**.

## Provenance

Calibration snapshot `12208630552`, score-table `4f8047aabe33`, model-set `73c84d00144b`. 1 general, 14 filegroup, 74 filetype routes.

## Limits

- False-positive-rate levels are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
