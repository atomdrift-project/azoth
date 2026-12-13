# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `12032830644`
- Rows: 7349534 (396396 malware, 6953138 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 80 | 90 | 100.00% | 0 | 0.00 | 3273803.38 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 207 | 100.00% | 0 | 0.00 | 1436791.86 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 292 | 100.00% | 0 | 0.00 | 1020690.94 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 13 | 950 | 100.00% | 0 | 0.00 | 314843.56 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 79 | 100.00% | 0 | 0.00 | 3721067.61 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 1456 | 100.00% | 0 | 0.00 | 205539.32 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/swift | calibrate_inherited | 3 | 7122 | 100.00% | 0 | 0.00 | 42054.23 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 8.823855687460489, "general": 7.395813963557204}` |
| filetypes/desktop_entry | calibrate_inherited | 2 | 2216 | 100.00% | 0 | 0.00 | 135095.14 | 0.000 | 100.00% | 100.00% | `{"filegroups/config": 6.113987026527959, "general": 7.395813963557204}` |
| filetypes/kotlin† | max_rule | 3374 | 12339 | 99.88% | 1 | 8104.38 | 38440.27 | 14.382 | 99.93% | 99.97% | `{"filegroups/source": 6.805830274448052, "filetypes/kotlin": 6.805830274448052, "general": 6.805830274448052}` |
| filetypes/cab† | specialist_primary_with_escape | 148 | 41 | 99.32% | 1 | 2439024.39 | 11055312.90 | 14.382 | 99.32% | 98.94% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/elf | joint_or_at_fp_1 | 25876 | 164828 | 99.02% | 1 | 606.69 | 2878.04 | 14.382 | 99.51% | 99.87% | `{"filegroups/native": 2.527726888656616, "filetypes/elf": 5.738871097564697, "general": 4.340210914611816}` |
| filetypes/package.json† | max_rule | 1448 | 145372 | 98.96% | 1 | 687.89 | 3263.22 | 14.382 | 99.44% | 99.99% | `{"filegroups/config": 6.941000401121614, "filetypes/package.json": 6.941000401121614, "general": 6.941000401121614}` |
| filetypes/rtf† | max_rule | 866 | 150 | 98.96% | 1 | 666666.67 | 3123381.69 | 14.382 | 99.42% | 99.02% | `{"filegroups/documents": 1.482299811506633, "filetypes/rtf": 1.482299811506633, "general": 1.482299811506633}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 10602 | 98.95% | 1 | 9432.18 | 44737.10 | 14.382 | 99.21% | 99.97% | `{"filegroups/config": 5.674336910247803, "filetypes/pkg_info": 2.1026203632354736, "general": 0.6681766510009766}` |
| filetypes/java_class† | max_rule | 1702 | 206330 | 98.94% | 1 | 484.66 | 2299.14 | 14.382 | 99.44% | 99.99% | `{"filegroups/bytecode": 8.998558136299302, "filetypes/java_class": 8.998558136299302, "general": 8.998558136299302}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22295 | 4157 | 98.78% | 1 | 24055.81 | 114066.13 | 14.382 | 99.38% | 98.96% | `{}` |
| filetypes/rar† | or_general_primary | 3051 | 21 | 98.72% | 1 | 4761904.76 | 20672537.90 | 14.382 | 99.34% | 98.70% | `{"filegroups/archives": null, "general": null}` |
| filetypes/lnk† | max_rule | 606 | 150 | 98.35% | 1 | 666666.67 | 3123381.69 | 14.382 | 99.09% | 98.54% | `{"filegroups/config": 6.112481721949969, "filetypes/lnk": 6.112481721949969, "general": 6.112481721949969}` |
| filetypes/ole_doc† | max_rule | 11045 | 3357 | 98.10% | 1 | 29788.50 | 141233.84 | 14.382 | 99.04% | 98.53% | `{"filegroups/documents": 5.866810697219041, "filetypes/ole_doc": 5.866810697219041, "general": 5.866810697219041}` |
| filetypes/batch† | specialist_primary_with_escape | 22692 | 2467 | 97.89% | 1 | 40535.06 | 192147.00 | 14.382 | 98.93% | 98.10% | `{"filegroups/scripts": 8.41882597146048, "filetypes/batch": 6.59797731220698, "general": 5.596867788593564}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 1039 | 97.75% | 1 | 96246.39 | 455758.06 | 14.382 | 98.86% | 97.99% | `{"filegroups/documents": 4.516839551364917, "filetypes/ooxml": 2.8442540460716037, "general": 5.584872363947972}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 88401 | 97.54% | 1 | 1131.21 | 5366.19 | 14.382 | 98.71% | 99.97% | `{}` |
| filetypes/static-lib† | max_rule | 128 | 2278 | 96.88% | 1 | 43898.16 | 208075.86 | 14.382 | 98.02% | 99.79% | `{"filegroups/native": 2.4890718020972558, "filetypes/static-lib": 2.4890718020972558, "general": 2.4890718020972558}` |
| filetypes/vbs† | max_rule | 1817 | 827 | 96.48% | 1 | 120918.98 | 572326.51 | 14.382 | 98.18% | 97.54% | `{"filegroups/scripts": 5.523191108199385, "filetypes/vbs": 5.523191108199385, "general": 5.523191108199385}` |
| filetypes/gem† | max_rule | 329 | 16590 | 96.35% | 1 | 6027.73 | 28591.50 | 14.382 | 97.99% | 99.92% | `{"filegroups/archives": 3.1435761219370404, "filetypes/gem": 3.1435761219370404, "general": 3.1435761219370404}` |
| filetypes/lua | no_policy | 23 | 5218 | 95.65% | 0 | 0.00 | 57395.03 | 0.000 | 97.78% | 99.98% | `{}` |
| filetypes/java | learned_blend_at_fp_1 | 416 | 36564 | 95.43% | 1 | 2734.93 | 12973.48 | 14.382 | 97.54% | 99.95% | `{}` |
| filetypes/json | joint_or_at_fp_1 | 218 | 109626 | 95.41% | 1 | 912.19 | 4327.24 | 14.382 | 97.42% | 99.99% | `{"filegroups/config": 5.344964027404785, "filetypes/json": 4.825523376464844, "general": 3.112276077270508}` |
| filetypes/python_bytecode | joint_or_at_fp_1 | 194 | 149723 | 95.36% | 1 | 667.90 | 3168.39 | 14.382 | 97.37% | 99.99% | `{"filegroups/bytecode": 7.365975856781006, "filetypes/python_bytecode": 1.2896170616149902, "general": 3.0798892974853516}` |
| filetypes/shell† | specialist_primary_with_escape | 2325 | 130601 | 95.10% | 1 | 765.69 | 3632.28 | 14.382 | 97.47% | 99.91% | `{"filegroups/scripts": 6.270759860893623, "filetypes/shell": 7.01074520795966, "general": 4.7679050664267475}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 80 | 90 | 100.00% | 0 | 0.00 | 3273803.38 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 207 | 100.00% | 0 | 0.00 | 1436791.86 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 292 | 100.00% | 0 | 0.00 | 1020690.94 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 13 | 950 | 100.00% | 0 | 0.00 | 314843.56 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 79 | 100.00% | 0 | 0.00 | 3721067.61 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 1456 | 100.00% | 0 | 0.00 | 205539.32 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/swift | calibrate_inherited | 3 | 7122 | 100.00% | 0 | 0.00 | 42054.23 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 8.058068779623948, "general": 6.66701730654581}` |
| filetypes/desktop_entry | calibrate_inherited | 2 | 2216 | 100.00% | 0 | 0.00 | 135095.14 | 0.000 | 100.00% | 100.00% | `{"filegroups/config": 6.113483936933806, "general": 6.66701730654581}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 8.12612932888018, "general": 6.66701730654581}` |
| filetypes/kotlin† | max_rule | 3374 | 12339 | 99.88% | 1 | 8104.38 | 38440.27 | 14.382 | 99.93% | 99.97% | `{"filegroups/source": 6.785400355788317, "filetypes/kotlin": 6.785400355788317, "general": 6.785400355788317}` |
| filetypes/cab† | specialist_primary_with_escape | 148 | 41 | 99.32% | 1 | 2439024.39 | 11055312.90 | 14.382 | 99.32% | 98.94% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/elf | joint_or_at_fp_1 | 25876 | 164828 | 99.02% | 1 | 606.69 | 2878.04 | 14.382 | 99.51% | 99.87% | `{"filegroups/native": 2.527726888656616, "filetypes/elf": 5.738871097564697, "general": 4.340210914611816}` |
| filetypes/package.json† | max_rule | 1448 | 145372 | 98.96% | 1 | 687.89 | 3263.22 | 14.382 | 99.44% | 99.99% | `{"filegroups/config": 6.885325230960839, "filetypes/package.json": 6.885325230960839, "general": 6.885325230960839}` |
| filetypes/rtf† | max_rule | 866 | 150 | 98.96% | 1 | 666666.67 | 3123381.69 | 14.382 | 99.42% | 99.02% | `{"filegroups/documents": 1.4822898445501114, "filetypes/rtf": 1.4822898445501114, "general": 1.4822898445501114}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 10602 | 98.95% | 1 | 9432.18 | 44737.10 | 14.382 | 99.21% | 99.97% | `{"filegroups/config": 5.674336910247803, "filetypes/pkg_info": 2.1026203632354736, "general": 0.6681766510009766}` |
| filetypes/java_class† | max_rule | 1702 | 206330 | 98.94% | 1 | 484.66 | 2299.14 | 14.382 | 99.44% | 99.99% | `{"filegroups/bytecode": 8.799946060856731, "filetypes/java_class": 8.799946060856731, "general": 8.799946060856731}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22295 | 4157 | 98.78% | 1 | 24055.81 | 114066.13 | 14.382 | 99.38% | 98.96% | `{}` |
| filetypes/rar† | or_general_primary | 3051 | 21 | 98.72% | 1 | 4761904.76 | 20672537.90 | 14.382 | 99.34% | 98.70% | `{"filegroups/archives": null, "general": null}` |
| filetypes/lnk† | max_rule | 606 | 150 | 98.35% | 1 | 666666.67 | 3123381.69 | 14.382 | 99.09% | 98.54% | `{"filegroups/config": 6.112365084636813, "filetypes/lnk": 6.112365084636813, "general": 6.112365084636813}` |
| filetypes/ole_doc† | max_rule | 11045 | 3357 | 98.10% | 1 | 29788.50 | 141233.84 | 14.382 | 99.04% | 98.53% | `{"filegroups/documents": 5.864615921186535, "filetypes/ole_doc": 5.864615921186535, "general": 5.864615921186535}` |
| filetypes/batch† | specialist_primary_with_escape | 22692 | 2467 | 97.89% | 1 | 40535.06 | 192147.00 | 14.382 | 98.93% | 98.10% | `{"filegroups/scripts": 8.418731557951538, "filetypes/batch": 6.597795711084389, "general": 5.596659050765615}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 1039 | 97.75% | 1 | 96246.39 | 455758.06 | 14.382 | 98.86% | 97.99% | `{"filegroups/documents": 4.516614920288578, "filetypes/ooxml": 2.844139061527731, "general": 5.584759172251721}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 88401 | 97.54% | 1 | 1131.21 | 5366.19 | 14.382 | 98.71% | 99.97% | `{}` |
| filetypes/static-lib† | max_rule | 128 | 2278 | 96.88% | 1 | 43898.16 | 208075.86 | 14.382 | 98.02% | 99.79% | `{"filegroups/native": 2.487700206658342, "filetypes/static-lib": 2.487700206658342, "general": 2.487700206658342}` |
| filetypes/vbs† | max_rule | 1817 | 827 | 96.48% | 1 | 120918.98 | 572326.51 | 14.382 | 98.18% | 97.54% | `{"filegroups/scripts": 5.522936386267955, "filetypes/vbs": 5.522936386267955, "general": 5.522936386267955}` |
| filetypes/gem† | max_rule | 329 | 16590 | 96.35% | 1 | 6027.73 | 28591.50 | 14.382 | 97.99% | 99.92% | `{"filegroups/archives": 3.130938417660809, "filetypes/gem": 3.130938417660809, "general": 3.130938417660809}` |
| filetypes/lua | no_policy | 23 | 5218 | 95.65% | 0 | 0.00 | 57395.03 | 0.000 | 97.78% | 99.98% | `{}` |
| filetypes/java | learned_blend_at_fp_1 | 416 | 36564 | 95.43% | 1 | 2734.93 | 12973.48 | 14.382 | 97.54% | 99.95% | `{}` |
| filetypes/json | joint_or_at_fp_1 | 218 | 109626 | 95.41% | 1 | 912.19 | 4327.24 | 14.382 | 97.42% | 99.99% | `{"filegroups/config": 5.344964027404785, "filetypes/json": 4.825523376464844, "general": 3.112276077270508}` |
| filetypes/python_bytecode | joint_or_at_fp_1 | 194 | 149723 | 95.36% | 1 | 667.90 | 3168.39 | 14.382 | 97.37% | 99.99% | `{"filegroups/bytecode": 7.365975856781006, "filetypes/python_bytecode": 1.2896170616149902, "general": 3.0798892974853516}` |
