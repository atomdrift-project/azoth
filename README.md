# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 73 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 69 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 2,554,984-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 2,555,289-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **6,000/100M** (**L5**) as the default false-positive rate (**79.89% recall**, 4,451/100M observed across covered file types on locked test).

Select an operating point with a relative preset (`-0`..`-9` / `level=0..9`, default `-5`) or an exact budget (`--fpr N` / `fpr=N`, per 100M benign files). For the full `L0`–`L9` table, `--fpr` reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (73), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Per-filetype performance

Frozen routing policies on locked test at **FPR 6000** (L5 default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR 6000 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`kotlin`](filetypes/kotlin/README.md) | 3,253 / 6,868 | 0.999863 | 0.999909 | 0.997999 | 99.66% | — |
| [`elf`](filetypes/elf/README.md) | 25,067 / 106,825 | 0.999924 | 0.999966 | 0.997380 | 99.48% | PR +0.006624 / ROC +0.006666 |
| [`pdf`](filetypes/pdf/README.md) | 22,484 / 3,534 | 0.999910 | 0.999397 | 0.992788 | 98.57% | PR +0.006610 / ROC +0.008197 |
| [`json`](filetypes/json/README.md) | 134 / 41,384 | 0.999038 | 0.999997 | 0.985075 | 98.51% | — |
| [`batch`](filetypes/batch/README.md) | 22,384 / 1,054 | 0.999995 | 0.999884 | 0.992098 | 98.43% | — |
| [`7z`](filetypes/7z/README.md) | 1,130 / 62 | 0.999587 | 0.992378 | 0.988874 | 98.32% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,364 / 9,385 | 0.999170 | 0.999778 | 0.989255 | 97.87% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,631 / 3,273 | 0.999922 | 0.999738 | 0.988970 | 97.84% | — |
| [`gem`](filetypes/gem/README.md) | 313 / 16,466 | 0.994912 | 0.998561 | 0.988691 | 97.76% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,513 / 712 | 0.999947 | 0.999366 | 0.984189 | 96.89% | — |
| [`java`](filetypes/java/README.md) | 375 / 23,730 | 0.997762 | 0.999960 | 0.980978 | 96.27% | — |
| [`lnk`](filetypes/lnk/README.md) | 547 / 154 | 0.999440 | 0.997946 | 0.978525 | 95.80% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,877 / 585 | 0.999626 | 0.998811 | 0.975490 | 95.42% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,632 / 185,487 | 0.997875 | 0.999978 | 0.973296 | 94.91% | — |
| [`dmg`](filetypes/dmg/README.md) | 39 / 104 | 0.991370 | 0.996055 | 0.948718 | 94.87% | — |
| [`powershell`](filetypes/powershell/README.md) | 827 / 906 | 0.998302 | 0.998388 | 0.970223 | 94.56% | — |
| [`rtf`](filetypes/rtf/README.md) | 878 / 108 | 0.993762 | 0.971263 | 0.970692 | 94.31% | — |
| [`macho`](filetypes/macho/README.md) | 681 / 4,520 | 0.996225 | 0.999363 | 0.965257 | 93.83% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,067 / 25,883 | 0.999560 | 0.999981 | 0.959024 | 92.13% | — |
| [`shell`](filetypes/shell/README.md) | 2,315 / 27,500 | 0.997401 | 0.999638 | 0.958380 | 92.01% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,158 / 234,558 | 0.999209 | 0.999940 | 0.956524 | 91.75% | — |
| [`jar`](filetypes/jar/README.md) | 580 / 4,469 | 0.988938 | 0.997995 | 0.925483 | 86.72% | — |
| [`html`](filetypes/html/README.md) | 12,067 / 66,070 | 0.998431 | 0.999473 | 0.928854 | 86.72% | — |
| [`php`](filetypes/php/README.md) | 703 / 71,323 | 0.992903 | 0.999909 | 0.926941 | 86.63% | — |
| [`msi`](filetypes/msi/README.md) | 670 / 132 | 0.993224 | 0.963190 | 0.917874 | 85.07% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 1,900 | 0.995713 | 0.999788 | 0.910569 | 83.58% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 463 / 2,765 | 0.942861 | 0.960888 | 0.905660 | 82.94% | — |
| [`png`](filetypes/png/README.md) | 1,037 / 56,419 | 0.992774 | 0.999830 | 0.906217 | 82.93% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 774 / 69 | 0.995000 | 0.954481 | 0.879596 | 78.81% | — |
| [`vsix`](filetypes/vsix/README.md) | 32 / 1,059 | 0.939471 | 0.995633 | 0.877193 | 78.12% | — |
| [`perl`](filetypes/perl/README.md) | 45 / 9,393 | 0.993308 | 0.999967 | 0.875000 | 77.78% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,255 / 33 | 0.998898 | 0.962200 | 0.869096 | 76.97% | — |
| [`pe`](filetypes/pe/README.md) | 205,250 / 33,017 | 0.999956 | 0.999738 | 0.852108 | 74.23% | PR +0.001656 / ROC +0.001538 |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 130 / 128,259 | 0.861920 | 0.998516 | 0.826667 | 71.54% | — |
| [`tar`](filetypes/tar/README.md) | 3,087 / 23,662 | 0.988125 | 0.997679 | 0.833679 | 71.53% | — |
| [`makefile`](filetypes/makefile/README.md) | 33 / 7,563 | 0.882013 | 0.998938 | 0.807018 | 69.70% | — |
| [`csharp`](filetypes/csharp/README.md) | 361 / 10,877 | 0.985000 | 0.999555 | 0.760274 | 61.50% | — |
| [`zip`](filetypes/zip/README.md) | 14,506 / 18,502 | 0.997853 | 0.998263 | 0.744852 | 59.35% | — |
| [`python`](filetypes/python/README.md) | 1,480 / 86,050 | 0.961127 | 0.998563 | 0.744383 | 59.32% | — |
| [`npm`](filetypes/npm/README.md) | 4,287 / 116,547 | 0.949400 | 0.993384 | 0.673166 | 50.73% | — |
| [`xml`](filetypes/xml/README.md) | 280 / 43,943 | 0.840376 | 0.987949 | 0.666667 | 50.36% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 118 / 5,110 | 0.810635 | 0.992030 | 0.617978 | 46.61% | — |
| [`c`](filetypes/c/README.md) | 1,872 / 201,312 | 0.927687 | 0.998430 | 0.626559 | 45.62% | — |
| [`whl`](filetypes/whl/README.md) | 608 / 14,336 | 0.946889 | 0.990135 | 0.624577 | 45.56% | — |
| [`crx`](filetypes/crx/README.md) | 243 / 2,360 | 0.923321 | 0.986008 | 0.621469 | 45.27% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 202 / 2,179 | 0.997074 | 0.999705 | 0.616438 | 44.55% | — |
| [`go_module`](filetypes/go_module/README.md) | 271 / 16,966 | 0.947292 | 0.993181 | 0.600000 | 43.17% | — |
| [`go`](filetypes/go/README.md) | 572 / 33,622 | 0.938095 | 0.998100 | 0.599022 | 42.83% | — |
| [`rust`](filetypes/rust/README.md) | 70 / 46,345 | 0.739660 | 0.999109 | 0.554455 | 40.00% | — |
| [`text`](filetypes/text/README.md) | 1,288 / 75,265 | 0.936324 | 0.998151 | 0.490941 | 32.61% | — |
| [`markdown`](filetypes/markdown/README.md) | 29 / 29,025 | 0.269417 | 0.975777 | 0.294118 | 17.24% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 28 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **2,176,793** | **0.9559** | **0.9982** | **0.8267** | **73.6%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Recall by FPR

<img src="recall_curve.svg" alt="Corpus-weighted recall by FPR" height="300" />

Corpus-weighted ensemble recall alongside the `general` single-model baseline and `filetypes/elf`. The dashed line marks **FPR 6000**.

## Provenance

Calibration snapshot `11789948121`, score-table `071c28b5a6af`, model-set `9cff2ed3bd1e`. 1 general, 14 filegroup, 73 filetype routes.

## Limits

- FPR budgets are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
