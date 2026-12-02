# Azoth

Static malware detection by routed ensemble. A general LightGBM model scores every file. Per-filetype specialists score files in their domain — PE, ELF, JavaScript, PDF, and 68 more. A file is flagged when any route's score crosses its operating-point threshold.

The point of routing is that the evidence differs by format. A PE's section table is signal. A PDF's stream dictionary is signal. A shell script's token distribution is signal. One generalist trained over all of them learns averages; a specialist trained on one of them learns the format.

Thresholds were fit on a 2,451,875-row dev partition (12.5% of the labeled corpus). The numbers in this README come from a locked 2,451,887-row test partition, disjoint from training and calibration. The bundle is loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). EMBER 2024 reference: Joyce et al., *KDD'25*.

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
| [`kotlin`](filetypes/kotlin/README.md) | 3,253 / 6,902 | 0.999602 | 0.999701 | 0.992815 | 99.82% | — |
| [`elf`](filetypes/elf/README.md) | 24,752 / 102,395 | 0.999949 | 0.999974 | 0.997712 | 99.55% | PR +0.006649 / ROC +0.006674 |
| [`batch`](filetypes/batch/README.md) | 22,347 / 1,058 | 0.999993 | 0.999849 | 0.994353 | 98.88% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,480 / 3,533 | 0.999882 | 0.999217 | 0.993805 | 98.83% | PR +0.006582 / ROC +0.008017 |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 1,945 | 0.995426 | 0.999800 | 0.970588 | 98.51% | — |
| [`gem`](filetypes/gem/README.md) | 309 / 16,285 | 0.996773 | 0.999890 | 0.987013 | 98.38% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,592 / 3,280 | 0.999857 | 0.999533 | 0.990150 | 98.23% | — |
| [`ooxml`](filetypes/ooxml/README.md) | 8,506 / 714 | 0.999844 | 0.998245 | 0.990456 | 98.21% | — |
| [`lnk`](filetypes/lnk/README.md) | 546 / 154 | 0.999665 | 0.998787 | 0.989843 | 98.17% | — |
| [`7z`](filetypes/7z/README.md) | 1,116 / 60 | 0.999655 | 0.993526 | 0.988713 | 98.12% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,857 / 587 | 0.999512 | 0.998480 | 0.984265 | 97.68% | — |
| [`html`](filetypes/html/README.md) | 12,046 / 59,650 | 0.999579 | 0.999872 | 0.980284 | 96.17% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,068 / 25,826 | 0.999195 | 0.999965 | 0.974113 | 95.13% | — |
| [`java`](filetypes/java/README.md) | 378 / 23,706 | 0.989105 | 0.999906 | 0.968792 | 94.44% | — |
| [`rtf`](filetypes/rtf/README.md) | 878 / 108 | 0.993887 | 0.971579 | 0.970158 | 94.42% | — |
| [`json`](filetypes/json/README.md) | 141 / 41,174 | 0.929057 | 0.995559 | 0.960289 | 94.33% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 204 / 2,095 | 0.997451 | 0.999736 | 0.962025 | 93.14% | — |
| [`shell`](filetypes/shell/README.md) | 2,284 / 26,723 | 0.996947 | 0.999468 | 0.962106 | 92.82% | — |
| [`powershell`](filetypes/powershell/README.md) | 805 / 812 | 0.998146 | 0.998035 | 0.950521 | 90.68% | — |
| [`php`](filetypes/php/README.md) | 699 / 71,210 | 0.994463 | 0.999942 | 0.947526 | 90.41% | — |
| [`macho`](filetypes/macho/README.md) | 474 / 4,226 | 0.992713 | 0.999143 | 0.937568 | 90.30% | — |
| [`pe`](filetypes/pe/README.md) | 197,804 / 31,797 | 0.999959 | 0.999756 | 0.946572 | 89.86% | PR +0.001659 / ROC +0.001556 |
| [`java_class`](filetypes/java_class/README.md) | 1,626 / 185,411 | 0.995901 | 0.999972 | 0.943274 | 89.48% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 713 / 71 | 0.995046 | 0.952650 | 0.928783 | 87.80% | — |
| [`dmg`](filetypes/dmg/README.md) | 38 / 98 | 0.989635 | 0.994629 | 0.929577 | 86.84% | — |
| [`perl`](filetypes/perl/README.md) | 44 / 9,319 | 0.989061 | 0.999951 | 0.904762 | 86.36% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 467 / 2,193 | 0.964432 | 0.985304 | 0.923963 | 85.87% | — |
| [`go`](filetypes/go/README.md) | 580 / 33,570 | 0.949723 | 0.994377 | 0.913649 | 84.83% | — |
| [`msi`](filetypes/msi/README.md) | 672 / 131 | 0.993248 | 0.962962 | 0.899428 | 81.85% | — |
| [`png`](filetypes/png/README.md) | 1,073 / 55,334 | 0.988203 | 0.999696 | 0.893333 | 81.17% | — |
| [`jar`](filetypes/jar/README.md) | 552 / 4,346 | 0.988755 | 0.998502 | 0.888889 | 81.16% | — |
| [`vsix`](filetypes/vsix/README.md) | 31 / 1,037 | 0.894789 | 0.986624 | 0.877193 | 80.65% | — |
| [`javascript`](filetypes/javascript/README.md) | 16,913 / 233,948 | 0.999187 | 0.999931 | 0.888860 | 80.03% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 129 / 126,269 | 0.966596 | 0.999336 | 0.859649 | 75.97% | — |
| [`tar`](filetypes/tar/README.md) | 3,064 / 19,436 | 0.990210 | 0.997546 | 0.855067 | 74.90% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,952 / 9,372 | 0.999191 | 0.999753 | 0.847107 | 73.51% | — |
| [`csharp`](filetypes/csharp/README.md) | 363 / 10,864 | 0.990868 | 0.999731 | 0.835200 | 71.90% | — |
| [`python`](filetypes/python/README.md) | 1,434 / 85,704 | 0.959635 | 0.998843 | 0.799005 | 67.22% | — |
| [`makefile`](filetypes/makefile/README.md) | 33 / 7,444 | 0.788753 | 0.970806 | 0.763636 | 63.64% | — |
| [`npm`](filetypes/npm/README.md) | 4,055 / 86,973 | 0.932508 | 0.986647 | 0.764545 | 61.90% | — |
| [`crx`](filetypes/crx/README.md) | 251 / 2,345 | 0.945105 | 0.988046 | 0.742574 | 59.76% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 128 / 5,094 | 0.633728 | 0.881339 | 0.731707 | 58.59% | — |
| [`rust`](filetypes/rust/README.md) | 55 / 46,244 | 0.670274 | 0.999042 | 0.631579 | 54.55% | — |
| [`whl`](filetypes/whl/README.md) | 654 / 12,240 | 0.908411 | 0.982425 | 0.686687 | 52.45% | — |
| [`xml`](filetypes/xml/README.md) | 280 / 43,113 | 0.816787 | 0.984386 | 0.662100 | 51.79% | — |
| [`go_module`](filetypes/go_module/README.md) | 302 / 14,152 | 0.949207 | 0.992234 | 0.660793 | 49.67% | — |
| [`github_actions`](filetypes/github_actions/README.md) | 33 / 2,853 | 0.805889 | 0.996729 | 0.571429 | 48.48% | — |
| [`zip`](filetypes/zip/README.md) | 14,289 / 18,252 | 0.998047 | 0.998551 | 0.611880 | 44.08% | — |
| [`c`](filetypes/c/README.md) | 1,881 / 200,944 | 0.919815 | 0.998119 | 0.605993 | 43.54% | — |
| [`text`](filetypes/text/README.md) | 1,291 / 68,121 | 0.938387 | 0.997928 | 0.574094 | 40.51% | — |
| [`markdown`](filetypes/markdown/README.md) | 31 / 28,929 | 0.286235 | 0.941395 | 0.350000 | 22.58% | — |
| `dos_com` | 1,244 / 25 | 0.998841 | 0.944807 | 0.030087 | 1.53% | — |
| [`jsp`](filetypes/jsp/README.md) | 45 / 27 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **2,104,928** | **0.9561** | **0.9969** | **0.8460** | **76.4%** | — |

PR AUC summarizes recall against precision across operating points. Recall@L25 is the selection-budget headline; for filetypes whose calibration slice cannot resolve L25 (one FP plus an estimated additional 24 FP/100M) empirically, that level shares an operating point with its neighbours (its measured ceiling). EMBER 2024 deltas are reported where Joyce et al. publish per-filetype numbers (Table 5, All files → X).

## Recall by FP level (pool-adjusted)

<img src="recall_curve.svg" alt="Corpus-weighted recall by FP level (pool-adjusted)" height="300" />

The corpus-weighted ensemble curve weights each filetype's ensemble recall by the number of labeled files in that filetype, answering: "If I draw a random file from the labeled corpus, what fraction of malware do we catch at this FP budget?" The general curve is the single-model baseline on the full evaluated dataset. filetypes/elf is shown for comparison — a single strong route that resolves across levels, so the corpus-weighted line (dominated by large, near-flat routes like pe) can be read against it. The vertical dashed line marks the L25 deploy operating point.

## Provenance

Calibration snapshot `11256664438`, score-table `0093ed275fc6`, model-set `57054225de2e`. 1 general, 62 filegroup, 72 filetype routes.

## Limits

- The level is a pool-adjusted calibration target. Interpolation or extrapolation does not guarantee the future FP rate; more representative benign data improves rate estimation.
- The split is content-deduplicated by `canonical_sha256`, not family-aware. Campaign-level generalization may be overstated.
- Deployment distribution may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
