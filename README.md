# Azoth

Static malware detection by routed ensemble. A general LightGBM model scores every file. Per-filetype specialists score files in their domain — PE, ELF, JavaScript, PDF, and 69 more. A file is flagged when any route's score crosses its operating-point threshold.

The point of routing is that the evidence differs by format. A PE's section table is signal. A PDF's stream dictionary is signal. A shell script's token distribution is signal. One generalist trained over all of them learns averages; a specialist trained on one of them learns the format.

Thresholds were fit on a 2,513,355-row dev partition (12.5% of the labeled corpus). The numbers in this README come from a locked 2,513,546-row test partition, disjoint from training and calibration. The bundle is loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). EMBER 2024 reference: Joyce et al., *KDD'25*.

## Use

Input is a JSON report produced by `cleave`. Output is one verdict — `benign` or `hostile` — qualified by a severity level L0..L25000. Scan reads the hostile threshold at the chosen level (consumers can label anything firing above the configured critical level as suspicious if they want a softer tier); the deployed default is L25 (one FP plus an estimated additional 24 FP/100M). Lower levels tighten the operating point; higher levels loosen it.

## False-positive levels

For N benign files, L0 allows zero observed calibration FPs; positive L has a continuous allowance `1 + (L - 1) * N / 100_000_000`, rounded down for an integer count budget. L1 allows one FP; L25 adds an estimated 24 FP/100M beyond that initial FP. Components share the final filetype decision allowance. These are calibration targets, not guaranteed future rates; interpolated or extrapolated estimates and uncertainty are separate from observed counts. See the [shared level definition](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md).

Only detection regressions at L0 through L25 (inclusive) can block model acceptance. Higher levels remain reportable. Calibration allowances apply at every level; empirical test FP overruns do not block installation by default.

## Bundle layout

`config.json` records the deployed thresholds. Each route lives in its own subdirectory: `general/`, one of 14 `filegroups/<name>/`, or one of 73 `filetypes/<name>/`. A route directory carries a `models/seed_*.onnx` ensemble (LightGBM trees exported to ONNX, one file per training seed) and `feature_spec.json` (the features those models expect). Scores are the models' raw probabilities — there is no separate probability calibrator.

Further reading: [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) for routing details, [GENERALIST_MODEL.md](GENERALIST_MODEL.md) for the single-model baseline. License: Apache 2.0.

## Per-filetype Ensemble Performance

Each row reports the frozen routing policy on the locked test partition. PR AUC and ROC AUC rank signed policy margins; F1 and recall measure actual decisions at L25 (one FP plus an estimated additional 24 FP/100M). Observed false-positive rates can differ from the dev calibration target.

A filetype appears here when it has at least 25 malware and 25 benign in the test slice, or at least 100 of each across the full labeled corpus. Pure archive wrappers (zip, tar, gz, …), `data`, and `unknown` are excluded — their score reflects the container's shape, not the classifier's quality.

**Selection and reporting.** Models train on train; thresholds and routing policies are selected on dev using the exported production ensembles. Test measures those saved decisions. An ensemble can perform worse than a specialist on test; the report preserves that result.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ L25 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`kotlin`](filetypes/kotlin/README.md) | 3,253 / 6,882 | 0.999787 | 0.999771 | 0.997540 | 99.72% | — |
| [`elf`](filetypes/elf/README.md) | 24,916 / 106,795 | 0.999924 | 0.999963 | 0.998432 | 99.69% | PR +0.006624 / ROC +0.006663 |
| [`pdf`](filetypes/pdf/README.md) | 22,485 / 3,532 | 0.999897 | 0.999307 | 0.993960 | 98.80% | PR +0.006597 / ROC +0.008107 |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,614 / 3,272 | 0.999921 | 0.999737 | 0.993462 | 98.78% | — |
| [`batch`](filetypes/batch/README.md) | 22,372 / 1,051 | 0.999995 | 0.999891 | 0.993273 | 98.66% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,364 / 9,381 | 0.999680 | 0.999945 | 0.991504 | 98.39% | — |
| [`7z`](filetypes/7z/README.md) | 1,122 / 61 | 0.999636 | 0.993242 | 0.989228 | 98.22% | — |
| [`lnk`](filetypes/lnk/README.md) | 546 / 154 | 0.999716 | 0.998977 | 0.987061 | 97.80% | — |
| [`gem`](filetypes/gem/README.md) | 312 / 16,403 | 0.996105 | 0.997051 | 0.983766 | 97.12% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 1,912 | 0.994509 | 0.999696 | 0.984848 | 97.01% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,512 / 712 | 0.999930 | 0.999164 | 0.984309 | 96.91% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,630 / 185,442 | 0.997385 | 0.999981 | 0.982544 | 96.69% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,874 / 585 | 0.999529 | 0.998481 | 0.981275 | 96.48% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,067 / 25,879 | 0.998965 | 0.999953 | 0.980448 | 96.34% | — |
| [`json`](filetypes/json/README.md) | 134 / 41,370 | 0.999665 | 0.999999 | 0.977273 | 96.27% | — |
| [`java`](filetypes/java/README.md) | 374 / 23,728 | 0.997490 | 0.999953 | 0.980926 | 96.26% | — |
| [`shell`](filetypes/shell/README.md) | 2,295 / 27,377 | 0.997874 | 0.999476 | 0.979365 | 96.17% | — |
| [`dmg`](filetypes/dmg/README.md) | 39 / 100 | 0.985823 | 0.993333 | 0.902439 | 94.87% | — |
| [`rtf`](filetypes/rtf/README.md) | 878 / 108 | 0.993762 | 0.971526 | 0.970692 | 94.31% | — |
| [`macho`](filetypes/macho/README.md) | 568 / 4,514 | 0.995346 | 0.999335 | 0.963834 | 93.84% | — |
| [`powershell`](filetypes/powershell/README.md) | 814 / 875 | 0.998473 | 0.998543 | 0.961171 | 92.75% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 202 / 2,175 | 0.995253 | 0.999511 | 0.958974 | 92.57% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,121 / 234,395 | 0.999035 | 0.999934 | 0.954641 | 91.40% | — |
| [`msi`](filetypes/msi/README.md) | 670 / 133 | 0.993070 | 0.962462 | 0.938486 | 88.81% | — |
| [`jar`](filetypes/jar/README.md) | 571 / 4,434 | 0.989369 | 0.998698 | 0.934944 | 88.09% | — |
| [`html`](filetypes/html/README.md) | 12,063 / 64,732 | 0.998996 | 0.999583 | 0.931390 | 87.16% | — |
| [`php`](filetypes/php/README.md) | 702 / 71,288 | 0.994324 | 0.999927 | 0.929278 | 87.04% | — |
| [`perl`](filetypes/perl/README.md) | 45 / 9,392 | 0.991337 | 0.999957 | 0.928571 | 86.67% | — |
| [`pe`](filetypes/pe/README.md) | 200,854 / 32,990 | 0.999965 | 0.999794 | 0.919449 | 85.09% | PR +0.001665 / ROC +0.001594 |
| [`vsix`](filetypes/vsix/README.md) | 31 / 1,056 | 0.948824 | 0.994593 | 0.912281 | 83.87% | — |
| [`png`](filetypes/png/README.md) | 1,036 / 56,390 | 0.993659 | 0.999853 | 0.907846 | 83.20% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 462 / 2,395 | 0.953160 | 0.978089 | 0.900000 | 81.82% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 750 / 69 | 0.993167 | 0.936232 | 0.883617 | 79.47% | — |
| [`csharp`](filetypes/csharp/README.md) | 361 / 10,877 | 0.994208 | 0.999823 | 0.882716 | 79.22% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,255 / 33 | 0.998707 | 0.955644 | 0.870112 | 77.13% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 130 / 128,246 | 0.934967 | 0.998782 | 0.842553 | 76.15% | — |
| [`tar`](filetypes/tar/README.md) | 3,069 / 21,519 | 0.990322 | 0.998109 | 0.851374 | 74.19% | — |
| [`python`](filetypes/python/README.md) | 1,475 / 86,015 | 0.965763 | 0.998638 | 0.831956 | 71.66% | — |
| [`zip`](filetypes/zip/README.md) | 14,321 / 18,452 | 0.997469 | 0.997962 | 0.796673 | 66.21% | — |
| [`makefile`](filetypes/makefile/README.md) | 31 / 7,548 | 0.825119 | 0.997765 | 0.769231 | 64.52% | — |
| [`rust`](filetypes/rust/README.md) | 70 / 46,317 | 0.842330 | 0.999464 | 0.756303 | 64.29% | — |
| [`npm`](filetypes/npm/README.md) | 4,123 / 96,433 | 0.982204 | 0.998070 | 0.719851 | 56.25% | — |
| [`xml`](filetypes/xml/README.md) | 281 / 43,960 | 0.852879 | 0.989022 | 0.713318 | 56.23% | — |
| [`crx`](filetypes/crx/README.md) | 243 / 2,360 | 0.930208 | 0.987625 | 0.694960 | 53.91% | — |
| [`go_module`](filetypes/go_module/README.md) | 267 / 15,982 | 0.966251 | 0.993603 | 0.686131 | 52.81% | — |
| [`whl`](filetypes/whl/README.md) | 604 / 13,166 | 0.948110 | 0.991497 | 0.684039 | 52.15% | — |
| [`github_actions`](filetypes/github_actions/README.md) | 33 / 2,870 | 0.796866 | 0.995544 | 0.629630 | 51.52% | — |
| [`go`](filetypes/go/README.md) | 574 / 33,609 | 0.960555 | 0.998822 | 0.651817 | 48.43% | — |
| [`c`](filetypes/c/README.md) | 1,872 / 201,283 | 0.925495 | 0.998297 | 0.651062 | 48.29% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 118 / 5,106 | 0.828920 | 0.993074 | 0.617143 | 45.76% | — |
| [`text`](filetypes/text/README.md) | 1,286 / 75,134 | 0.940089 | 0.998282 | 0.587206 | 41.76% | — |
| [`markdown`](filetypes/markdown/README.md) | 29 / 29,017 | 0.277657 | 0.943932 | 0.388889 | 24.14% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 27 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **2,147,467** | **0.9647** | **0.9981** | **0.8599** | **78.2%** | — |

PR AUC summarizes recall against precision across operating points. Recall@L25 is the selection-budget headline; for filetypes whose calibration slice cannot resolve L25 (one FP plus an estimated additional 24 FP/100M) empirically, that level shares an operating point with its neighbours (its measured ceiling). EMBER 2024 deltas are reported where Joyce et al. publish per-filetype numbers (Table 5, All files → X).

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="Corpus-weighted recall by FP level (pool-adjusted)" height="300" />

The corpus-weighted ensemble curve weights each filetype's ensemble recall by the number of labeled files in that filetype, answering: "If I draw a random file from the labeled corpus, what fraction of malware do we catch at this FP budget?" The general curve is the single-model baseline on the full evaluated dataset. filetypes/elf is shown for comparison — a single strong route that resolves across levels, so the corpus-weighted line (dominated by large, near-flat routes like pe) can be read against it. The vertical dashed line marks the L25 deploy operating point.

## Provenance

Calibration snapshot `11644118702`, score-table `c5cd5bdcbb1a`, model-set `bf3814bb726e`. 1 general, 14 filegroup, 73 filetype routes.

## Limits

- The level is a pool-adjusted calibration target. Interpolation or extrapolation does not guarantee the future FP rate; more representative benign data improves rate estimation.
- The split is content-deduplicated by `canonical_sha256`, not family-aware. Campaign-level generalization may be overstated.
- Deployment distribution may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
