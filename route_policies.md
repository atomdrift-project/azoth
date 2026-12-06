# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `11644118702`
- Rows: 2513355 (381710 malware, 2131645 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/mp3 | no_policy | 16 | 57 | 100.00% | 0 | 0.00 | 5119948.37 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 136 | 100.00% | 0 | 0.00 | 2178661.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9886791265232675, "general": 0.9996389188601866}` |
| filetypes/applescript | no_policy | 11 | 74 | 100.00% | 0 | 0.00 | 3967438.39 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 701 | 100.00% | 0 | 0.00 | 426439.41 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 742 | 100.00% | 0 | 0.00 | 402923.58 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/kotlin† | max_rule | 3372 | 6738 | 99.85% | 1 | 14841.20 | 70385.08 | 46.912 | 99.91% | 99.94% | `{"filegroups/source": 0.9994984797347232, "filetypes/kotlin": 0.9994984797347232, "general": 0.9994984797347232}` |
| filetypes/elf | joint_or_at_fp_1 | 25267 | 106832 | 99.63% | 1 | 936.05 | 4440.41 | 46.912 | 99.81% | 99.93% | `{"filegroups/native": 0.8500940799713135, "filetypes/elf": 0.9426401257514954, "general": 0.9980369210243225}` |
| filetypes/cab† | specialist_primary_with_escape | 111 | 16 | 99.10% | 1 | 6250000.00 | 26395739.73 | 46.912 | 99.10% | 98.43% | `{"filegroups/archives": 1.0000001192092896, "filetypes/cab": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/package.json† | max_rule | 1433 | 9394 | 98.95% | 1 | 10645.09 | 50488.82 | 46.912 | 99.44% | 99.85% | `{"filegroups/config": 0.9991559989546247, "filetypes/package.json": 0.9991559989546247, "general": 0.9991559989546247}` |
| filetypes/pdf† | max_rule | 22284 | 3461 | 98.73% | 1 | 28893.38 | 136992.18 | 46.912 | 99.36% | 98.90% | `{"filegroups/documents": 0.9900786240746356, "filetypes/pdf": 0.9900786240746356, "general": 0.9900786240746356}` |
| filetypes/ole_doc† | max_rule | 10999 | 3085 | 98.70% | 1 | 32414.91 | 153678.67 | 46.912 | 99.34% | 98.98% | `{"filegroups/documents": 0.9953477532409706, "filetypes/ole_doc": 0.9953477532409706, "general": 0.9953477532409706}` |
| filetypes/rar† | or_general_primary | 2936 | 10 | 98.67% | 1 | 10000000.00 | 39416330.24 | 46.912 | 99.31% | 98.64% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/batch | learned_blend_at_fp_1 | 22578 | 1062 | 98.48% | 1 | 94161.96 | 445904.99 | 46.912 | 99.23% | 98.54% | `{}` |
| filetypes/dmg | no_policy | 42 | 55 | 97.62% | 0 | 0.00 | 5301105.50 | 0.000 | 98.80% | 98.97% | `{}` |
| filetypes/lnk† | max_rule | 571 | 149 | 97.55% | 1 | 671140.94 | 3144081.01 | 46.912 | 98.67% | 97.92% | `{"filegroups/config": 0.9891040319854038, "filetypes/lnk": 0.9891040319854038, "general": 0.9891040319854038}` |
| filetypes/7z† | max_rule | 1133 | 69 | 97.35% | 1 | 1449275.36 | 6691432.89 | 46.912 | 98.61% | 97.42% | `{"filegroups/archives": 0.9850644552962916, "filetypes/7z": 0.9850644552962916, "general": 0.9850644552962916}` |
| filetypes/json | learned_blend_at_fp_0 | 208 | 41024 | 97.12% | 0 | 0.00 | 7302.12 | 0.000 | 98.54% | 99.99% | `{}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1169 | 25954 | 96.75% | 1 | 3852.97 | 18276.65 | 46.912 | 98.31% | 99.86% | `{}` |
| filetypes/vbs | learned_blend_at_fp_1 | 1767 | 563 | 96.72% | 1 | 177619.89 | 839808.29 | 46.912 | 98.30% | 97.47% | `{}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8440 | 686 | 96.56% | 1 | 145772.59 | 689641.29 | 46.912 | 98.25% | 96.81% | `{"filegroups/documents": 0.9913142126886952, "filetypes/ooxml": 0.9815788889704856, "general": 0.9982714137941896}` |
| filetypes/java_class† | max_rule | 1634 | 186165 | 96.45% | 1 | 537.16 | 2548.18 | 46.912 | 98.16% | 99.97% | `{"filegroups/bytecode": 0.9998900950623094, "filetypes/java_class": 0.9998900950623094, "general": 0.9998900950623094}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1871 | 96.12% | 1 | 53447.35 | 253293.48 | 46.912 | 97.64% | 99.70% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 186 | 2176 | 95.70% | 1 | 45955.88 | 217821.02 | 46.912 | 97.53% | 99.62% | `{"filegroups/config": 0.9873684644699097, "filetypes/pkg_info": 0.7147952318191528, "general": 0.6610947847366333}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 24026 | 95.43% | 1 | 4162.16 | 19743.17 | 46.912 | 97.54% | 99.92% | `{}` |
| filetypes/shell† | specialist_primary_with_escape | 2253 | 27010 | 95.30% | 1 | 3702.33 | 17562.15 | 46.912 | 97.57% | 99.63% | `{"filegroups/scripts": 0.9947089616527455, "filetypes/shell": 0.9988700127342546, "general": 0.9924438815757325}` |
| filetypes/data† | max_rule | 732 | 25574 | 95.22% | 1 | 3910.22 | 18548.20 | 46.912 | 97.48% | 99.86% | `{"filegroups/data": 0.9967777458345831, "filegroups/data_recovery": 0.9967777458345831, "general": 0.9967777458345831}` |
| filetypes/gem | joint_or_at_fp_0 | 329 | 16313 | 95.14% | 1 | 6130.08 | 29076.93 | 46.912 | 97.36% | 99.90% | `{"filegroups/archives": 0.9707307815551758, "filetypes/gem": 0.9640169739723206, "general": 0.9269240498542786}` |
| filetypes/powershell† | max_rule | 816 | 929 | 94.36% | 1 | 107642.63 | 509614.25 | 46.912 | 97.04% | 97.31% | `{"filegroups/scripts": 0.9969555333889176, "filetypes/powershell": 0.9969555333889176, "general": 0.9969555333889176}` |
| filetypes/rtf† | specialist_primary_with_escape | 865 | 126 | 93.87% | 1 | 793650.79 | 3709497.07 | 46.912 | 96.78% | 94.55% | `{"filegroups/documents": 0.8498341613940026, "filetypes/rtf": 0.8478719845372575, "general": 0.9347460909381946}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/mp3 | no_policy | 16 | 57 | 100.00% | 0 | 0.00 | 5119948.37 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 136 | 100.00% | 0 | 0.00 | 2178661.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9881443012670988, "general": 0.99954610730617}` |
| filetypes/applescript | no_policy | 11 | 74 | 100.00% | 0 | 0.00 | 3967438.39 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 701 | 100.00% | 0 | 0.00 | 426439.41 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 742 | 100.00% | 0 | 0.00 | 402923.58 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/kotlin† | max_rule | 3372 | 6738 | 99.85% | 1 | 14841.20 | 70385.08 | 46.912 | 99.91% | 99.94% | `{"filegroups/source": 0.9994939467668027, "filetypes/kotlin": 0.9994939467668027, "general": 0.9994939467668027}` |
| filetypes/elf | joint_or_at_fp_1 | 25267 | 106832 | 99.63% | 1 | 936.05 | 4440.41 | 46.912 | 99.81% | 99.93% | `{"filegroups/native": 0.8500940799713135, "filetypes/elf": 0.9426401257514954, "general": 0.9980369210243225}` |
| filetypes/cab† | specialist_primary_with_escape | 111 | 16 | 99.10% | 1 | 6250000.00 | 26395739.73 | 46.912 | 99.10% | 98.43% | `{"filegroups/archives": 1.0000001192092896, "filetypes/cab": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/package.json† | max_rule | 1433 | 9394 | 98.95% | 1 | 10645.09 | 50488.82 | 46.912 | 99.44% | 99.85% | `{"filegroups/config": 0.9991481177112321, "filetypes/package.json": 0.9991481177112321, "general": 0.9991481177112321}` |
| filetypes/pdf† | max_rule | 22284 | 3461 | 98.73% | 1 | 28893.38 | 136992.18 | 46.912 | 99.36% | 98.90% | `{"filegroups/documents": 0.9900734564162984, "filetypes/pdf": 0.9900734564162984, "general": 0.9900734564162984}` |
| filetypes/ole_doc† | max_rule | 10999 | 3085 | 98.70% | 1 | 32414.91 | 153678.67 | 46.912 | 99.34% | 98.98% | `{"filegroups/documents": 0.9953435745407355, "filetypes/ole_doc": 0.9953435745407355, "general": 0.9953435745407355}` |
| filetypes/rar† | or_general_primary | 2936 | 10 | 98.67% | 1 | 10000000.00 | 39416330.24 | 46.912 | 99.31% | 98.64% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/batch | learned_blend_at_fp_1 | 22578 | 1062 | 98.48% | 1 | 94161.96 | 445904.99 | 46.912 | 99.23% | 98.54% | `{}` |
| filetypes/dmg | no_policy | 42 | 55 | 97.62% | 0 | 0.00 | 5301105.50 | 0.000 | 98.80% | 98.97% | `{}` |
| filetypes/lnk† | max_rule | 571 | 149 | 97.55% | 1 | 671140.94 | 3144081.01 | 46.912 | 98.67% | 97.92% | `{"filegroups/config": 0.9891035448895641, "filetypes/lnk": 0.9891035448895641, "general": 0.9891035448895641}` |
| filetypes/7z† | max_rule | 1133 | 69 | 97.35% | 1 | 1449275.36 | 6691432.89 | 46.912 | 98.61% | 97.42% | `{"filegroups/archives": 0.9850633690181688, "filetypes/7z": 0.9850633690181688, "general": 0.9850633690181688}` |
| filetypes/json | learned_blend_at_fp_0 | 208 | 41024 | 97.12% | 0 | 0.00 | 7302.12 | 0.000 | 98.54% | 99.99% | `{}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1169 | 25954 | 96.75% | 1 | 3852.97 | 18276.65 | 46.912 | 98.31% | 99.86% | `{}` |
| filetypes/vbs | learned_blend_at_fp_1 | 1767 | 563 | 96.72% | 1 | 177619.89 | 839808.29 | 46.912 | 98.30% | 97.47% | `{}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8440 | 686 | 96.56% | 1 | 145772.59 | 689641.29 | 46.912 | 98.25% | 96.81% | `{"filegroups/documents": 0.9913118207707187, "filetypes/ooxml": 0.981571166683643, "general": 0.9982707529997048}` |
| filetypes/java_class† | max_rule | 1634 | 186165 | 96.45% | 1 | 537.16 | 2548.18 | 46.912 | 98.16% | 99.97% | `{"filegroups/bytecode": 0.9998826877580826, "filetypes/java_class": 0.9998826877580826, "general": 0.9998826877580826}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1871 | 96.12% | 1 | 53447.35 | 253293.48 | 46.912 | 97.64% | 99.70% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 186 | 2176 | 95.70% | 1 | 45955.88 | 217821.02 | 46.912 | 97.53% | 99.62% | `{"filegroups/config": 0.9873684644699097, "filetypes/pkg_info": 0.7147952318191528, "general": 0.6610947847366333}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 24026 | 95.43% | 1 | 4162.16 | 19743.17 | 46.912 | 97.54% | 99.92% | `{}` |
| filetypes/shell† | specialist_primary_with_escape | 2253 | 27010 | 95.30% | 1 | 3702.33 | 17562.15 | 46.912 | 97.57% | 99.63% | `{"filegroups/scripts": 0.9944848098021154, "filetypes/shell": 0.9988515268937332, "general": 0.992109736771956}` |
| filetypes/data† | max_rule | 732 | 25574 | 95.22% | 1 | 3910.22 | 18548.20 | 46.912 | 97.48% | 99.86% | `{"filegroups/data": 0.996675742451732, "filegroups/data_recovery": 0.996675742451732, "general": 0.996675742451732}` |
| filetypes/gem | joint_or_at_fp_0 | 329 | 16313 | 95.14% | 1 | 6130.08 | 29076.93 | 46.912 | 97.36% | 99.90% | `{"filegroups/archives": 0.9707307815551758, "filetypes/gem": 0.9640169739723206, "general": 0.9269240498542786}` |
| filetypes/powershell† | max_rule | 816 | 929 | 94.36% | 1 | 107642.63 | 509614.25 | 46.912 | 97.04% | 97.31% | `{"filegroups/scripts": 0.9969534848854156, "filetypes/powershell": 0.9969534848854156, "general": 0.9969534848854156}` |
| filetypes/rtf† | specialist_primary_with_escape | 865 | 126 | 93.87% | 1 | 793650.79 | 3709497.07 | 46.912 | 96.78% | 94.55% | `{"filegroups/documents": 0.849832293669682, "filetypes/rtf": 0.8478680571752407, "general": 0.9347390398619969}` |
