# Azoth

Static malware detection by routed LightGBM ensemble. A general model scores every file; 74 per-filetype and 14 filegroup specialists score files in their domain (PE, ELF, JavaScript, PDF, and 70 more). A file is flagged when its combined score crosses the active operating point.

Evidence differs by format: a PE's section table, a PDF's stream dictionary, a shell script's token distribution. A generalist learns averages across formats; a specialist learns the format itself.

Loaded at scan time by [Atomdrift Scan](https://github.com/atomdrift-project/scan). Thresholds are fit on a 8,111,338-row dev split (12.5% of the labeled corpus); every number below comes from a disjoint 8,111,421-row locked test split.

## Operating points

Azoth serves multiple operating points, tuned for the lowest false-positive rate that yields 77–84% recall. We recommend **FPR500** (**S5**) as the default false-positive-rate level (**82.16% recall**, 1,161/100M observed across covered file types on locked test).

Select an operating point with a sensitivity level (`-0`..`-9` / `level=0..9`, default `-5`) or a false-positive-rate level (`--fpr N` / `fpr=N`, per 100M benign files). For the full `S0`–`S9` table, the false-positive-rate reference, and calibration diagnostics, see [LEVELS.md](LEVELS.md).

## Bundle layout

Input is a JSON report from `cleave`; output is `benign` or `hostile`. `config.json` holds the served curve and thresholds. Routes live under `general/`, `filegroups/<name>/` (14), and `filetypes/<name>/` (74), each with ONNX tree ensembles (`models/seed_*.onnx`) and `feature_spec.json`. Scores are raw LightGBM probabilities.

Docs: [LEVELS.md](LEVELS.md) · [ENSEMBLE_MODEL.md](ENSEMBLE_MODEL.md) · [GENERALIST_MODEL.md](GENERALIST_MODEL.md). License: Apache 2.0.

## Sensitivity and false-positive rate

Higher sensitivity catches more malware and flags more benign files. The curve plots locked-test recall against the measured false-positive rate (population-weighted across covered file types); the dashed line shows the dev calibration target. Targets are fit on dev, not guaranteed in production—choose a level from the measured rate. Exact `--fpr` cuts, 95% intervals, and calibration diagnostics are in [LEVELS.md](LEVELS.md).

<img src="recall_curve.svg" alt="Recall vs. measured false-positive rate across sensitivity levels S0–S9" height="380" />

| Level | Flag | Recall | Measured FP / 100M | Target / 100M |
|---|---|---:|---:|---:|
| S0 | `-0` | 0.04% | 10 (1 in 9.9M)* | 16 |
| S1 | `-1` | 0.29% | 19 (1 in 5.3M)* | 31 |
| S2 | `-2` | 14.81% | 48 (1 in 2.1M)* | 63 |
| S3 | `-3` | 48.80% | 254 (1 in 393k) | 125 |
| S4 | `-4` | 71.82% | 579 (1 in 173k) | 250 |
| **S5 (default)** | **`-5`** | **82.16%** | **1,161 (1 in 86k)** | **500** |
| S6 | `-6` | 86.59% | 1,742 (1 in 57k) | 1,000 |
| S7 | `-7` | 88.62% | 3,574 (1 in 28k) | 2,000 |
| S8 | `-8` | 89.72% | 4,829 (1 in 21k) | 4,000 |
| S9 | `-9` | 89.73% | 4,829 (1 in 21k) | 8,000 |

*Fewer than 10 test false positives; rate is mostly sampling interval.*

## Per-filetype performance

Frozen routing policies on locked test at **FPR500** (S5, the default). PR AUC and ROC AUC rank served curve coordinates. Lists filetypes with ≥25 malware and ≥25 benign on test (or ≥100 each overall), excluding pure archive wrappers, `data`, and `unknown`. An ensemble can trail a specialist on test; results are reported verbatim.

| File type | Test mal / ben | PR AUC | ROC AUC | F1 | Recall @ FPR500 | Δ vs EMBER 2024 |
|---|---:|---:|---:|---:|---:|---:|
| [`applescript`](filetypes/applescript/README.md) | 27 / 202 | 1.000000 | 1.000000 | 1.000000 | 100.00% | — |
| [`dex`](filetypes/dex/README.md) | 86 / 123 | 0.999601 | 0.999716 | 0.988506 | 100.00% | — |
| [`kotlin`](filetypes/kotlin/README.md) | 3,254 / 13,384 | 0.999771 | 0.999855 | 0.998155 | 99.75% | — |
| [`elf`](filetypes/elf/README.md) | 25,646 / 173,149 | 0.999969 | 0.999995 | 0.997870 | 99.57% | PR +0.006669 / ROC +0.006695 |
| [`ooxml`](filetypes/ooxml/README.md) | 8,519 / 1,113 | 0.999965 | 0.999735 | 0.993090 | 98.70% | — |
| [`static-lib`](filetypes/static-lib/README.md) | 67 / 2,309 | 0.997693 | 0.999929 | 0.963504 | 98.51% | — |
| [`gem`](filetypes/gem/README.md) | 316 / 16,710 | 0.996750 | 0.999806 | 0.987302 | 98.42% | — |
| [`ole_doc`](filetypes/ole_doc/README.md) | 10,691 / 3,559 | 0.999921 | 0.999754 | 0.989127 | 97.86% | — |
| [`pdf`](filetypes/pdf/README.md) | 22,486 / 4,448 | 0.999898 | 0.999452 | 0.988939 | 97.81% | PR +0.006598 / ROC +0.008252 |
| [`batch`](filetypes/batch/README.md) | 22,533 / 2,853 | 0.999989 | 0.999910 | 0.985526 | 97.15% | — |
| [`package.json`](filetypes/package.json/README.md) | 1,374 / 160,891 | 0.999270 | 0.999993 | 0.981872 | 96.58% | — |
| [`ruby`](filetypes/ruby/README.md) | 1,077 / 89,943 | 0.998453 | 0.999977 | 0.979167 | 96.01% | — |
| [`vbs`](filetypes/vbs/README.md) | 1,938 / 896 | 0.999555 | 0.999023 | 0.972185 | 94.69% | — |
| [`rtf`](filetypes/rtf/README.md) | 880 / 150 | 0.999916 | 0.999523 | 0.970760 | 94.32% | — |
| [`pkg_info`](filetypes/pkg_info/README.md) | 209 / 12,044 | 0.999954 | 0.999999 | 0.965347 | 93.30% | — |
| [`html`](filetypes/html/README.md) | 12,086 / 124,178 | 0.999443 | 0.999907 | 0.957848 | 91.94% | — |
| [`java_class`](filetypes/java_class/README.md) | 1,709 / 206,895 | 0.999455 | 0.999993 | 0.955379 | 91.46% | — |
| [`dmg`](filetypes/dmg/README.md) | 44 / 106 | 0.987361 | 0.993568 | 0.930233 | 90.91% | — |
| [`lua`](filetypes/lua/README.md) | 33 / 5,799 | 0.943630 | 0.990531 | 0.923077 | 90.91% | — |
| [`7z`](filetypes/7z/README.md) | 1,159 / 138 | 0.999603 | 0.996705 | 0.949275 | 90.42% | — |
| [`powershell`](filetypes/powershell/README.md) | 913 / 14,939 | 0.996842 | 0.999780 | 0.923439 | 85.87% | — |
| [`macho`](filetypes/macho/README.md) | 778 / 15,214 | 0.996942 | 0.999826 | 0.920943 | 85.35% | — |
| [`json`](filetypes/json/README.md) | 146 / 123,244 | 0.992069 | 0.999976 | 0.918519 | 84.93% | — |
| [`tar`](filetypes/tar/README.md) | 3,140 / 32,696 | 0.991194 | 0.998920 | 0.913133 | 84.36% | — |
| [`shell`](filetypes/shell/README.md) | 2,374 / 153,672 | 0.994389 | 0.999802 | 0.905991 | 82.81% | — |
| [`java`](filetypes/java/README.md) | 378 / 43,903 | 0.997854 | 0.999980 | 0.901163 | 82.01% | — |
| [`jar`](filetypes/jar/README.md) | 605 / 6,483 | 0.990899 | 0.998823 | 0.897179 | 81.49% | — |
| [`pe`](filetypes/pe/README.md) | 214,835 / 63,163 | 0.999969 | 0.999898 | 0.892883 | 80.65% | PR +0.001669 / ROC +0.001698 |
| [`vsix`](filetypes/vsix/README.md) | 30 / 1,095 | 0.914393 | 0.982466 | 0.888889 | 80.00% | — |
| [`php`](filetypes/php/README.md) | 734 / 226,695 | 0.976667 | 0.999886 | 0.883827 | 79.29% | — |
| [`python_sdist`](filetypes/python_sdist/README.md) | 464 / 3,053 | 0.988678 | 0.996858 | 0.880579 | 78.66% | — |
| [`python_bytecode`](filetypes/python_bytecode/README.md) | 208 / 155,249 | 0.956936 | 0.998740 | 0.876344 | 78.37% | — |
| [`msi`](filetypes/msi/README.md) | 654 / 132 | 0.989224 | 0.944346 | 0.874355 | 77.68% | — |
| [`lnk`](filetypes/lnk/README.md) | 579 / 159 | 0.999058 | 0.996752 | 0.870497 | 77.20% | — |
| [`makefile`](filetypes/makefile/README.md) | 34 / 17,604 | 0.888089 | 0.999250 | 0.866667 | 76.47% | — |
| [`npm`](filetypes/npm/README.md) | 3,909 / 162,305 | 0.978313 | 0.997936 | 0.851656 | 74.32% | — |
| [`dos_com`](filetypes/dos_com/README.md) | 1,257 / 59 | 0.997544 | 0.950238 | 0.851142 | 74.14% | — |
| [`rust`](filetypes/rust/README.md) | 91 / 242,631 | 0.880129 | 0.999889 | 0.804878 | 72.53% | — |
| [`png`](filetypes/png/README.md) | 1,045 / 71,149 | 0.991345 | 0.999843 | 0.830442 | 71.00% | — |
| [`python`](filetypes/python/README.md) | 1,559 / 419,056 | 0.985298 | 0.999938 | 0.822114 | 70.11% | — |
| [`javascript`](filetypes/javascript/README.md) | 17,721 / 2,405,554 | 0.989388 | 0.999907 | 0.820119 | 69.52% | — |
| [`apk_android`](filetypes/apk_android/README.md) | 849 / 225 | 0.994996 | 0.985101 | 0.818308 | 69.49% | — |
| [`whl`](filetypes/whl/README.md) | 604 / 17,403 | 0.955406 | 0.995180 | 0.799209 | 66.89% | — |
| [`nupkg`](filetypes/nupkg/README.md) | 36 / 11,334 | 0.945781 | 0.999782 | 0.800000 | 66.67% | — |
| [`perl`](filetypes/perl/README.md) | 49 / 17,982 | 0.982264 | 0.999922 | 0.790123 | 65.31% | — |
| [`c`](filetypes/c/README.md) | 1,906 / 314,064 | 0.960915 | 0.999639 | 0.751870 | 60.65% | — |
| [`zip`](filetypes/zip/README.md) | 14,911 / 22,549 | 0.998640 | 0.999064 | 0.742134 | 59.00% | — |
| [`xml`](filetypes/xml/README.md) | 331 / 58,735 | 0.868443 | 0.986793 | 0.737643 | 58.61% | — |
| [`go_module`](filetypes/go_module/README.md) | 324 / 44,622 | 0.961278 | 0.998913 | 0.707510 | 55.25% | — |
| [`crx`](filetypes/crx/README.md) | 245 / 2,602 | 0.928282 | 0.986794 | 0.670241 | 51.02% | — |
| [`go`](filetypes/go/README.md) | 581 / 575,760 | 0.994146 | 0.999993 | 0.647264 | 47.85% | — |
| [`jpeg`](filetypes/jpeg/README.md) | 119 / 7,485 | 0.796681 | 0.994292 | 0.576471 | 41.18% | — |
| [`text`](filetypes/text/README.md) | 1,309 / 220,144 | 0.930404 | 0.999151 | 0.467563 | 30.56% | — |
| [`markdown`](filetypes/markdown/README.md) | 33 / 254,450 | 0.368405 | 0.997525 | 0.216216 | 12.12% | — |
| [`csharp`](filetypes/csharp/README.md) | 364 / 21,085 | 0.985756 | 0.999747 | 0.215686 | 12.09% | — |
| [`cab`](filetypes/cab/README.md) | 170 / 52 | 1.000000 | 1.000000 | 0.181818 | 10.00% | — |
| [`jsp`](filetypes/jsp/README.md) | 46 / 55 | 1.000000 | 1.000000 | 0.000000 | 0.00% | — |
| [`asp`](filetypes/asp/README.md) | 46 / 35 | 0.999065 | 0.998758 | 0.000000 | 0.00% | — |
| **Weighted avg** (by test pop) | **6,933,038** | **0.9585** | **0.9995** | **0.7980** | **69.0%** | — |

EMBER 2024 deltas compare against Joyce et al., *KDD'25* (Table 5, All files → X).

## Provenance

Calibration snapshot `12248438710`, score-table `da5c202bbcbc`, model-set `e8998c27afbb`. 1 general, 14 filegroup, 74 filetype routes.

## Limits

- False-positive-rate levels are dev calibration targets, not guaranteed production rates, and reflect model decisions alone (excluding Scan's rule-based traits).
- Splits are content-deduplicated by `canonical_sha256`, not family-aware; campaign generalization may be overstated.
- Production file-type distributions may differ from the training corpus.

## Sources

[MalwareBazaar](https://bazaar.abuse.ch/), [VirusShare](https://virusshare.com/), [Backstabber's Knife Collection](https://dasfreak.github.io/Backstabbers-Knife-Collection/), [DataDog malicious-software-packages-dataset](https://github.com/DataDog/malicious-software-packages-dataset), [VX Underground](https://vx-underground.org/), [PyPI MalRegistry](https://github.com/lxyeternal/pypi_malregistry), [Linux Malware Samples](https://github.com/MalwareSamples/Linux-Malware-Samples), [Tim (Wadhwa-)Brown's Linux Malware Repo](https://github.com/timb-machine/linux-malware), [Javascript Malware Collection](https://github.com/HynekPetrak/javascript-malware-collection), [ObjectiveSee macOS Malware Collection](https://github.com/objective-see/Malware), [Practical Security Analytics PE Malware ML Dataset](https://practicalsecurityanalytics.com/pe-malware-machine-learning-dataset/), [Ultimate RAT Collection](https://github.com/Cryakl/Ultimate-RAT-Collection).
