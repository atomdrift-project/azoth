# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `11899786282`
- Rows: 6466759 (393103 malware, 6073656 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 71 | 84 | 100.00% | 0 | 0.00 | 3503503.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 22 | 197 | 100.00% | 0 | 0.00 | 1509172.39 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 271 | 100.00% | 0 | 0.00 | 1099348.77 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 77 | 100.00% | 0 | 0.00 | 3815851.07 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 852 | 100.00% | 0 | 0.00 | 350994.34 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 1310 | 100.00% | 0 | 0.00 | 228420.58 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 7.737870284211233, "general": 7.142641684302639}` |
| filetypes/kotlin† | max_rule | 3375 | 10633 | 99.85% | 1 | 9404.68 | 44606.69 | 16.465 | 99.91% | 99.96% | `{"filegroups/source": 8.302215211973222, "filetypes/kotlin": 8.302215211973222, "general": 8.302215211973222}` |
| filetypes/elf† | max_rule | 25676 | 149837 | 99.50% | 1 | 667.39 | 3165.98 | 16.465 | 99.75% | 99.93% | `{"filegroups/native": 4.537374317859931, "filetypes/elf": 4.537374317859931, "general": 4.537374317859931}` |
| filetypes/cab† | specialist_primary_with_escape | 140 | 32 | 99.29% | 1 | 3125000.00 | 13984946.03 | 16.465 | 99.29% | 98.84% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/java_class† | specialist_primary_with_escape | 1690 | 204662 | 98.99% | 1 | 488.61 | 2317.88 | 16.465 | 99.46% | 99.99% | `{"filegroups/bytecode": 5.054961281075559, "filetypes/java_class": 7.050080467366801, "general": 2.886565006273677}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22295 | 4047 | 98.91% | 1 | 24709.66 | 117165.08 | 16.465 | 99.45% | 99.07% | `{}` |
| filetypes/rar† | or_general_primary | 3014 | 18 | 98.67% | 1 | 5555555.56 | 23766091.51 | 16.465 | 99.32% | 98.65% | `{"filegroups/archives": null, "general": null}` |
| filetypes/batch | learned_blend_at_fp_1 | 22652 | 2232 | 98.27% | 1 | 44802.87 | 212360.56 | 16.465 | 99.12% | 98.42% | `{}` |
| filetypes/ole_doc† | max_rule | 11037 | 3262 | 98.17% | 1 | 30656.04 | 145344.67 | 16.465 | 99.07% | 98.58% | `{"filegroups/documents": 5.135881393366941, "filetypes/ole_doc": 5.135881393366941, "general": 5.135881393366941}` |
| filetypes/lnk | learned_blend_at_fp_0 | 604 | 148 | 97.68% | 1 | 675675.68 | 3165056.51 | 16.465 | 98.74% | 98.01% | `{}` |
| filetypes/rtf† | specialist_primary_with_escape | 866 | 136 | 97.58% | 1 | 735294.12 | 3440490.17 | 16.465 | 98.71% | 97.80% | `{"filegroups/documents": 1.1224392405009616, "filetypes/rtf": 1.7180053872266263, "general": 2.6619794660920193}` |
| filetypes/json† | max_rule | 218 | 89371 | 96.79% | 1 | 1118.93 | 5307.95 | 16.465 | 98.14% | 99.99% | `{"filegroups/config": 4.579884422343006, "filetypes/json": 4.579884422343006, "general": 4.579884422343006}` |
| filetypes/vbs | learned_blend_at_fp_0 | 1794 | 728 | 96.71% | 1 | 137362.64 | 649956.58 | 16.465 | 98.30% | 97.62% | `{}` |
| filetypes/package.json† | max_rule | 1444 | 119769 | 96.54% | 1 | 834.94 | 3960.78 | 16.465 | 98.20% | 99.96% | `{"filegroups/config": 7.1115962770591485, "filetypes/package.json": 7.1115962770591485, "general": 7.1115962770591485}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 1003 | 96.29% | 1 | 99700.90 | 472085.75 | 16.465 | 98.11% | 96.68% | `{"filegroups/documents": 5.041847936408605, "filetypes/ooxml": 3.5240392533353893, "general": 6.358566367161813}` |
| filetypes/lua | no_policy | 22 | 4616 | 95.45% | 0 | 0.00 | 64877.82 | 0.000 | 97.67% | 99.98% | `{}` |
| filetypes/gem† | max_rule | 329 | 16544 | 95.44% | 1 | 6044.49 | 28670.99 | 16.465 | 97.52% | 99.91% | `{"filegroups/archives": 3.679407571252672, "filetypes/gem": 3.679407571252672, "general": 3.679407571252672}` |
| filetypes/ruby | learned_blend_at_fp_0 | 1177 | 85255 | 95.41% | 1 | 1172.95 | 5564.20 | 16.465 | 97.61% | 99.94% | `{}` |
| filetypes/dmg | no_policy | 43 | 65 | 95.35% | 0 | 0.00 | 4504225.81 | 0.000 | 97.62% | 98.15% | `{}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 31665 | 95.19% | 0 | 0.00 | 9460.26 | 0.000 | 97.54% | 99.94% | `{}` |
| filetypes/powershell | learned_blend_at_fp_0 | 866 | 3818 | 94.80% | 1 | 26191.72 | 124189.09 | 16.465 | 97.27% | 99.02% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 9725 | 94.74% | 1 | 10282.78 | 48770.71 | 16.465 | 97.04% | 99.89% | `{"filegroups/config": 4.349293231964111, "filetypes/pkg_info": 0.5551139712333679, "general": 0.6681766510009766}` |
| filetypes/data† | max_rule | 761 | 442741 | 94.61% | 1 | 225.87 | 1071.47 | 16.465 | 97.17% | 99.99% | `{"filegroups/data": 6.565535324735476, "filegroups/data_recovery": 6.565535324735476, "general": 6.565535324735476}` |
| filetypes/static-lib | learned_blend_at_fp_0 | 128 | 2263 | 94.53% | 1 | 44189.13 | 209453.92 | 16.465 | 96.80% | 99.67% | `{}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 71 | 84 | 100.00% | 0 | 0.00 | 3503503.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 22 | 197 | 100.00% | 0 | 0.00 | 1509172.39 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 271 | 100.00% | 0 | 0.00 | 1099348.77 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 77 | 100.00% | 0 | 0.00 | 3815851.07 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 852 | 100.00% | 0 | 0.00 | 350994.34 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 1310 | 100.00% | 0 | 0.00 | 228420.58 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 7.70676193842657, "general": 6.881372180559344}` |
| filetypes/kotlin† | max_rule | 3375 | 10633 | 99.85% | 1 | 9404.68 | 44606.69 | 16.465 | 99.91% | 99.96% | `{"filegroups/source": 8.282605916872363, "filetypes/kotlin": 8.282605916872363, "general": 8.282605916872363}` |
| filetypes/elf† | max_rule | 25676 | 149837 | 99.50% | 1 | 667.39 | 3165.98 | 16.465 | 99.75% | 99.93% | `{"filegroups/native": 4.515841503678198, "filetypes/elf": 4.515841503678198, "general": 4.515841503678198}` |
| filetypes/cab† | specialist_primary_with_escape | 140 | 32 | 99.29% | 1 | 3125000.00 | 13984946.03 | 16.465 | 99.29% | 98.84% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/java_class† | specialist_primary_with_escape | 1690 | 204662 | 98.99% | 1 | 488.61 | 2317.88 | 16.465 | 99.46% | 99.99% | `{"filegroups/bytecode": 5.028500044450603, "filetypes/java_class": 6.941429790794237, "general": 2.744927868031648}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22295 | 4047 | 98.91% | 1 | 24709.66 | 117165.08 | 16.465 | 99.45% | 99.07% | `{}` |
| filetypes/rar† | or_general_primary | 3014 | 18 | 98.67% | 1 | 5555555.56 | 23766091.51 | 16.465 | 99.32% | 98.65% | `{"filegroups/archives": null, "general": null}` |
| filetypes/batch | learned_blend_at_fp_1 | 22652 | 2232 | 98.27% | 1 | 44802.87 | 212360.56 | 16.465 | 99.12% | 98.42% | `{}` |
| filetypes/ole_doc† | max_rule | 11037 | 3262 | 98.17% | 1 | 30656.04 | 145344.67 | 16.465 | 99.07% | 98.58% | `{"filegroups/documents": 5.1354684451576285, "filetypes/ole_doc": 5.1354684451576285, "general": 5.1354684451576285}` |
| filetypes/lnk | learned_blend_at_fp_0 | 604 | 148 | 97.68% | 1 | 675675.68 | 3165056.51 | 16.465 | 98.74% | 98.01% | `{}` |
| filetypes/rtf† | specialist_primary_with_escape | 866 | 136 | 97.58% | 1 | 735294.12 | 3440490.17 | 16.465 | 98.71% | 97.80% | `{"filegroups/documents": 1.1223653834433058, "filetypes/rtf": 1.71797251386916, "general": 2.6618546994773027}` |
| filetypes/json† | max_rule | 218 | 89371 | 96.79% | 1 | 1118.93 | 5307.95 | 16.465 | 98.14% | 99.99% | `{"filegroups/config": 4.452283035408845, "filetypes/json": 4.452283035408845, "general": 4.452283035408845}` |
| filetypes/vbs | learned_blend_at_fp_0 | 1794 | 728 | 96.71% | 1 | 137362.64 | 649956.58 | 16.465 | 98.30% | 97.62% | `{}` |
| filetypes/package.json† | max_rule | 1444 | 119769 | 96.54% | 1 | 834.94 | 3960.78 | 16.465 | 98.20% | 99.96% | `{"filegroups/config": 7.071517230290203, "filetypes/package.json": 7.071517230290203, "general": 7.071517230290203}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 1003 | 96.29% | 1 | 99700.90 | 472085.75 | 16.465 | 98.11% | 96.68% | `{"filegroups/documents": 5.041405127545476, "filetypes/ooxml": 3.523742091996351, "general": 6.358006689263789}` |
| filetypes/lua | no_policy | 22 | 4616 | 95.45% | 0 | 0.00 | 64877.82 | 0.000 | 97.67% | 99.98% | `{}` |
| filetypes/gem† | max_rule | 329 | 16544 | 95.44% | 1 | 6044.49 | 28670.99 | 16.465 | 97.52% | 99.91% | `{"filegroups/archives": 3.671086484896684, "filetypes/gem": 3.671086484896684, "general": 3.671086484896684}` |
| filetypes/ruby | learned_blend_at_fp_0 | 1177 | 85255 | 95.41% | 1 | 1172.95 | 5564.20 | 16.465 | 97.61% | 99.94% | `{}` |
| filetypes/dmg | no_policy | 43 | 65 | 95.35% | 0 | 0.00 | 4504225.81 | 0.000 | 97.62% | 98.15% | `{}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 31665 | 95.19% | 0 | 0.00 | 9460.26 | 0.000 | 97.54% | 99.94% | `{}` |
| filetypes/powershell | learned_blend_at_fp_0 | 866 | 3818 | 94.80% | 1 | 26191.72 | 124189.09 | 16.465 | 97.27% | 99.02% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 9725 | 94.74% | 1 | 10282.78 | 48770.71 | 16.465 | 97.04% | 99.89% | `{"filegroups/config": 4.349293231964111, "filetypes/pkg_info": 0.5551139712333679, "general": 0.6681766510009766}` |
| filetypes/data† | max_rule | 761 | 442741 | 94.61% | 1 | 225.87 | 1071.47 | 16.465 | 97.17% | 99.99% | `{"filegroups/data": 5.9537261240717685, "filegroups/data_recovery": 5.9537261240717685, "general": 5.9537261240717685}` |
| filetypes/static-lib | learned_blend_at_fp_0 | 128 | 2263 | 94.53% | 1 | 44189.13 | 209453.92 | 16.465 | 96.80% | 99.67% | `{}` |
