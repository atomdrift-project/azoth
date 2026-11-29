# Azoth

Static malware detection by routed ensemble. A general LightGBM model scores every file. Per-filetype specialists score files in their domain — PE, ELF, JavaScript, PDF, and 68 more. A file is flagged when any route's score crosses its operating-point threshold.

The point of routing is that the evidence differs by format. A PE's section table is signal. A PDF's stream dictionary is signal. A shell script's token distribution is signal. One generalist trained over all of them learns averages; a specialist trained on one of them learns the format.

Thresholds were fit on a 2,442,334-row dev partition (12.5% of the labeled corpus). The numbers in this README come from a locked 2,442,320-row test partition, disjoint from training and calibration. The bundle is loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). EMBER 2024 reference: Joyce et al., *KDD'25*.

## Use

Input is a JSON report produced by `cleave`. Output is one verdict — `benign` or `hostile` — qualified by a severity level L0..L25000. Scan reads the hostile threshold at the chosen level (consumers can label anything firing above the configured critical level as suspicious if they want a softer tier); the deployed default is L25 (one FP plus an estimated additional 24 FP/100M). Lower levels tighten the operating point; higher levels loosen it.

## False-positive levels

For N benign files, L0 allows zero observed calibration FPs; positive L has a continuous allowance `1 + (L - 1) * N / 100_000_000`, rounded down for an integer count budget. L1 allows one FP; L25 adds an estimated 24 FP/100M beyond that initial FP. Components share the final filetype decision allowance. These are calibration targets, not guaranteed future rates; interpolated or extrapolated estimates and uncertainty are separate from observed counts. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md).

Only detection regressions at L0 through L25 (inclusive) can block model acceptance. Higher levels remain reportable. Calibration allowances apply at every level; empirical test FP overruns do not block installation by default.

## Bundle layout

`config.json` records the deployed thresholds. Each route lives in its own subdirectory: `general/`, one of 62 `filegroups/<name>/`, or one of 72 `filetypes/<name>/`. A route directory carries a `models/seed_*.onnx` ensemble (LightGBM trees exported to ONNX, one file per training seed) and `feature_spec.json` (the features those models expect). Scores are the models' raw probabilities — there is no separate probability calibrator.

Further reading: [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) for routing details, [GENERALIST_MODEL.md](GENERALIST_MODEL.md) for the single-model baseline. License: Apache 2.0.

## Per-filetype Ensemble Performance

Each row reports the frozen routing policy on the locked test partition. PR AUC and ROC AUC rank signed policy margins; F1 and recall measure actual decisions at L25 (one FP plus an estimated additional 24 FP/100M). Observed false-positive rates can differ from the dev calibration target.

A filetype appears here when it has at least 25 malware and 25 benign in the test slice, or at least 100 of each across the full labeled corpus. Pure archive wrappers (zip, tar, gz, …), `data`, and `unknown` are excluded — their score reflects the container's shape, not the classifier's quality.

**Selection and reporting.** Models train on train; thresholds and routing policies are selected on dev using the exported production ensembles. Test measures those saved decisions. An ensemble can perform worse than a specialist on test; the report preserves that result.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ L25 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`kotlin`](filetypes/kotlin/README.md) | 3,253 / 6,942 | 0.999673 | 0.999747 | 0.992213 | 99.88% | — |
| [`batch`](filetypes/batch/README.md) | 22,345 / 1,054 | 0.999993 | 0.999852 | 0.994465 | 98.90% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,480 / 3,531 | 0.999887 | 0.999246 | 0.993984 | 98.86% | PR +0.006587 / ROC +0.008046 |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,587 / 3,281 | 0.999861 | 0.999552 | 0.991541 | 98.54% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 1,948 | 0.991557 | 0.999686 | 0.985075 | 98.51% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,852 / 586 | 0.999595 | 0.998735 | 0.988076 | 98.43% | — |
| [`lnk`](filetypes/lnk/README.md) | 546 / 154 | 0.999668 | 0.998799 | 0.990775 | 98.35% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,505 / 715 | 0.999857 | 0.998379 | 0.990635 | 98.26% | — |
| [`7z`](filetypes/7z/README.md) | 1,115 / 60 | 0.999665 | 0.993700 | 0.990054 | 98.21% | — |
| [`gem`](filetypes/gem/README.md) | 298 / 16,188 | 0.995523 | 0.999850 | 0.981513 | 97.99% | — |
| [`json`](filetypes/json/README.md) | 142 / 41,106 | 0.973042 | 0.997526 | 0.982206 | 97.18% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,959 / 9,365 | 0.999648 | 0.999866 | 0.984974 | 97.04% | — |
| [`elf`](filetypes/elf/README.md) | 24,669 / 102,366 | 0.999937 | 0.999981 | 0.981021 | 96.28% | PR +0.006637 / ROC +0.006681 |
| [`java`](filetypes/java/README.md) | 377 / 23,703 | 0.989359 | 0.999873 | 0.970109 | 94.69% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,068 / 25,819 | 0.999244 | 0.999967 | 0.972115 | 94.66% | — |
| [`rtf`](filetypes/rtf/README.md) | 878 / 108 | 0.999321 | 0.996689 | 0.971295 | 94.42% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 205 / 2,097 | 0.993075 | 0.999251 | 0.962217 | 93.17% | — |
| [`shell`](filetypes/shell/README.md) | 2,273 / 26,633 | 0.997374 | 0.999663 | 0.963587 | 93.14% | — |
| [`html`](filetypes/html/README.md) | 12,037 / 59,360 | 0.999550 | 0.999877 | 0.960904 | 92.50% | — |
| [`perl`](filetypes/perl/README.md) | 44 / 9,307 | 0.988734 | 0.999951 | 0.930233 | 90.91% | — |
| [`powershell`](filetypes/powershell/README.md) | 803 / 804 | 0.998552 | 0.998490 | 0.951697 | 90.78% | — |
| [`macho`](filetypes/macho/README.md) | 465 / 4,225 | 0.992318 | 0.999123 | 0.937360 | 90.11% | — |
| [`php`](filetypes/php/README.md) | 701 / 71,162 | 0.991538 | 0.999861 | 0.946737 | 90.01% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 709 / 71 | 0.993875 | 0.944596 | 0.927666 | 87.73% | — |
| [`jar`](filetypes/jar/README.md) | 546 / 4,292 | 0.988474 | 0.998511 | 0.917073 | 86.08% | — |
| [`dmg`](filetypes/dmg/README.md) | 38 / 97 | 0.988617 | 0.992675 | 0.914286 | 84.21% | — |
| [`go`](filetypes/go/README.md) | 580 / 33,539 | 0.963638 | 0.995470 | 0.897460 | 82.24% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 462 / 1,842 | 0.964215 | 0.985101 | 0.896552 | 81.60% | — |
| [`msi`](filetypes/msi/README.md) | 672 / 131 | 0.993619 | 0.964962 | 0.898361 | 81.55% | — |
| [`vsix`](filetypes/vsix/README.md) | 31 / 1,037 | 0.893384 | 0.983824 | 0.877193 | 80.65% | — |
| [`png`](filetypes/png/README.md) | 1,073 / 55,282 | 0.988733 | 0.999705 | 0.888660 | 80.34% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,626 / 185,366 | 0.998306 | 0.999985 | 0.878704 | 78.41% | — |
| [`csharp`](filetypes/csharp/README.md) | 363 / 10,862 | 0.990626 | 0.999722 | 0.866044 | 76.58% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,036 / 233,727 | 0.998289 | 0.999873 | 0.855205 | 74.77% | — |
| [`pe`](filetypes/pe/README.md) | 197,463 / 31,799 | 0.999954 | 0.999721 | 0.846288 | 73.35% | PR +0.001654 / ROC +0.001521 |
| [`tar`](filetypes/tar/README.md) | 3,060 / 19,095 | 0.990311 | 0.997647 | 0.842760 | 73.04% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 118 / 126,278 | 0.866743 | 0.999577 | 0.764444 | 72.88% | — |
| [`zip`](filetypes/zip/README.md) | 14,408 / 19,087 | 0.998036 | 0.998492 | 0.830907 | 71.09% | — |
| [`crx`](filetypes/crx/README.md) | 245 / 1,914 | 0.946381 | 0.989301 | 0.774510 | 64.49% | — |
| [`python`](filetypes/python/README.md) | 1,443 / 85,638 | 0.949575 | 0.998752 | 0.771094 | 63.96% | — |
| [`npm`](filetypes/npm/README.md) | 4,006 / 85,581 | 0.946580 | 0.989054 | 0.778354 | 63.73% | — |
| [`makefile`](filetypes/makefile/README.md) | 33 / 7,432 | 0.799610 | 0.997586 | 0.763636 | 63.64% | — |
| [`rust`](filetypes/rust/README.md) | 54 / 46,171 | 0.674508 | 0.999169 | 0.660000 | 61.11% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 128 / 5,093 | 0.634409 | 0.880238 | 0.729064 | 57.81% | — |
| [`github_actions`](filetypes/github_actions/README.md) | 33 / 2,849 | 0.775977 | 0.966091 | 0.620690 | 54.55% | — |
| [`whl`](filetypes/whl/README.md) | 614 / 10,338 | 0.913076 | 0.983000 | 0.676692 | 51.30% | — |
| [`xml`](filetypes/xml/README.md) | 279 / 43,123 | 0.819208 | 0.986535 | 0.619048 | 46.59% | — |
| [`c`](filetypes/c/README.md) | 1,881 / 200,839 | 0.918915 | 0.998044 | 0.617474 | 44.71% | — |
| [`text`](filetypes/text/README.md) | 1,288 / 67,645 | 0.936120 | 0.997729 | 0.580011 | 41.23% | — |
| [`go_module`](filetypes/go_module/README.md) | 304 / 12,466 | 0.914711 | 0.990416 | 0.548463 | 38.16% | — |
| [`markdown`](filetypes/markdown/README.md) | 31 / 28,899 | 0.292877 | 0.925786 | 0.324324 | 19.35% | — |
| [`jsp`](filetypes/jsp/README.md) | 45 / 26 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **2,096,271** | **0.9513** | **0.9970** | **0.8225** | **73.1%** | — |

PR AUC summarizes recall against precision across operating points. Recall@L25 is the selection-budget headline; for filetypes whose calibration slice cannot resolve L25 (one FP plus an estimated additional 24 FP/100M) empirically, that level shares an operating point with its neighbours (its measured ceiling). EMBER 2024 deltas are reported where Joyce et al. publish per-filetype numbers (Table 5, All files → X).

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="Corpus-weighted recall by FP level (pool-adjusted)" height="300" />

The corpus-weighted ensemble curve weights each filetype's ensemble recall by the number of labeled files in that filetype, answering: "If I draw a random file from the labeled corpus, what fraction of malware do we catch at this FP budget?" The general curve is the single-model baseline on the full evaluated dataset. filetypes/elf is shown for comparison — a single strong route that resolves across levels, so the corpus-weighted line (dominated by large, near-flat routes like pe) can be read against it. The vertical dashed line marks the L25 deploy operating point.

## Provenance

Calibration snapshot `11090898893`, score-table `e952ec76a05f`, model-set `ac5668bcdee2`. 1 general, 62 filegroup, 72 filetype routes.

## Limits

- The level is a pool-adjusted calibration target. Interpolation or extrapolation does not guarantee the future FP rate; more representative benign data improves rate estimation.
- The split is content-deduplicated by `canonical_sha256`, not family-aware. Campaign-level generalization may be overstated.
- Deployment distribution may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
