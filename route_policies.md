# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `12248438710`
- Rows: 8111338 (399465 malware, 7711873 benign)

## FPR50 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 85 | 97 | 100.00% | 0 | 0.00 | 3041180.40 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 208 | 100.00% | 0 | 0.00 | 1429933.83 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 18 | 4522 | 100.00% | 0 | 0.00 | 66226.01 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/gif | no_policy | 16 | 986 | 100.00% | 0 | 0.00 | 303365.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 310 | 100.00% | 0 | 0.00 | 961710.95 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 85 | 100.00% | 0 | 0.00 | 3463007.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1597 | 100.00% | 0 | 0.00 | 187409.16 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 137962 | 100.00% | 0 | 0.00 | 2171.39 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.731437500397253, "general": 7.91515588760376}` |
| filetypes/swift | calibrate_inherited | 3 | 7551 | 100.00% | 0 | 0.00 | 39665.45 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 14.572447908541054, "general": 7.91515588760376}` |
| filetypes/pub | calibrate_inherited | 2 | 19 | 100.00% | 0 | 0.00 | 14586850.33 | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.852264181531677, "general": 7.91515588760376}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.852264181531677, "general": 7.91515588760376}` |
| filetypes/kotlin | learned_blend_at_fp_0 | 3374 | 13282 | 99.91% | 1 | 7528.99 | 35711.46 | 12.967 | 99.94% | 99.98% | `{}` |
| filetypes/rar† | or_general_primary | 3074 | 23 | 99.84% | 1 | 4347826.09 | 19020396.67 | 12.967 | 99.90% | 99.81% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf† | specialist_primary_with_escape | 26030 | 172691 | 99.68% | 1 | 579.07 | 2746.99 | 12.967 | 99.84% | 99.96% | `{"filegroups/native": 1.9328494229833655, "filetypes/elf": 2.4380861667961766, "general": 4.404790972627973}` |
| filetypes/rtf | joint_or_at_fp_1 | 867 | 152 | 99.54% | 0 | 0.00 | 1951581.69 | 0.000 | 99.77% | 99.61% | `{"filegroups/documents": 0.5023481845855713, "filetypes/rtf": 0.279514342546463, "general": 2.4759867191314697}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 12351 | 99.47% | 0 | 0.00 | 24252.04 | 0.000 | 99.74% | 99.99% | `{"filegroups/config": 5.567516326904297, "filetypes/pkg_info": 1.882063627243042, "general": 1.8706634044647217}` |
| filetypes/lnk† | max_rule | 607 | 151 | 99.18% | 1 | 662251.66 | 3102953.12 | 12.967 | 99.50% | 99.21% | `{"filegroups/config": 4.94857033640692, "filetypes/lnk": 4.94857033640692, "general": 4.94857033640692}` |
| filetypes/package.json† | max_rule | 1448 | 161623 | 99.17% | 1 | 618.72 | 2935.11 | 12.967 | 99.55% | 99.99% | `{"filegroups/config": 7.471917900675021, "filetypes/package.json": 7.471917900675021, "general": 7.471917900675021}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4418 | 99.00% | 1 | 22634.68 | 107330.35 | 12.967 | 99.50% | 99.16% | `{}` |
| filetypes/ooxml | joint_or_at_fp_1 | 8441 | 1114 | 98.90% | 1 | 89766.61 | 425125.72 | 12.967 | 99.44% | 99.02% | `{"filegroups/documents": 4.443470478057861, "filetypes/ooxml": 1.0844043493270874, "general": 5.550412178039551}` |
| filetypes/java_class† | max_rule | 1712 | 207537 | 98.83% | 1 | 481.84 | 2285.77 | 12.967 | 99.38% | 99.99% | `{"filegroups/bytecode": 8.680549420491932, "filetypes/java_class": 8.680549420491932, "general": 8.680549420491932}` |
| filetypes/cab† | specialist_primary_with_escape | 166 | 47 | 98.80% | 1 | 2127659.57 | 9700098.59 | 12.967 | 99.09% | 98.59% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/ole_doc | joint_or_at_fp_1 | 11079 | 3404 | 98.68% | 1 | 29377.20 | 139284.86 | 12.967 | 99.33% | 98.99% | `{"filegroups/documents": 4.3906426429748535, "filetypes/ole_doc": 2.437746524810791, "general": 5.115828990936279}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 90886 | 98.47% | 1 | 1100.28 | 5219.47 | 12.967 | 99.19% | 99.98% | `{}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2266 | 98.44% | 0 | 0.00 | 132116.19 | 0.000 | 99.21% | 99.92% | `{"filegroups/native": 1.5167402029037476, "filetypes/static-lib": 0.43263816833496094, "general": 1.379189133644104}` |
| filetypes/batch | learned_blend_at_fp_1 | 22737 | 2857 | 97.59% | 1 | 35001.75 | 165934.81 | 12.967 | 98.78% | 97.85% | `{}` |
| filetypes/vbs | joint_or_at_fp_1 | 1823 | 888 | 97.48% | 1 | 112612.61 | 533094.15 | 12.967 | 98.69% | 98.27% | `{"filegroups/scripts": 6.089390754699707, "filetypes/vbs": 1.552855372428894, "general": 5.7235026359558105}` |
| filetypes/macho† | specialist_primary_with_escape | 836 | 15275 | 97.13% | 1 | 6546.64 | 31052.59 | 12.967 | 98.48% | 99.84% | `{"filegroups/native": 3.2999605714704447, "filetypes/macho": 5.445866514464155, "general": 5.388515640139614}` |
| filetypes/gem† | max_rule | 330 | 16613 | 96.67% | 1 | 6019.38 | 28551.92 | 12.967 | 98.15% | 99.93% | `{"filegroups/archives": 2.304939705224654, "filetypes/gem": 2.304939705224654, "general": 2.304939705224654}` |
| filetypes/html | learned_blend_at_fp_1 | 11791 | 123378 | 96.51% | 1 | 810.52 | 3844.93 | 12.967 | 98.22% | 99.70% | `{}` |

## FPR100 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/dex | learned_blend_at_fp_0 | 85 | 97 | 100.00% | 0 | 0.00 | 3041180.40 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 208 | 100.00% | 0 | 0.00 | 1429933.83 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 18 | 4522 | 100.00% | 0 | 0.00 | 66226.01 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/gif | no_policy | 16 | 986 | 100.00% | 0 | 0.00 | 303365.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 310 | 100.00% | 0 | 0.00 | 961710.95 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 85 | 100.00% | 0 | 0.00 | 3463007.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1597 | 100.00% | 0 | 0.00 | 187409.16 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 137962 | 100.00% | 0 | 0.00 | 2171.39 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.648137335295501, "general": 7.376888672116081}` |
| filetypes/swift | calibrate_inherited | 3 | 7551 | 100.00% | 0 | 0.00 | 39665.45 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 11.542502165894987, "general": 7.376888672116081}` |
| filetypes/pub | calibrate_inherited | 2 | 19 | 100.00% | 0 | 0.00 | 14586850.33 | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.839455307992074, "general": 7.376888672116081}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.839455307992074, "general": 7.376888672116081}` |
| filetypes/kotlin | learned_blend_at_fp_0 | 3374 | 13282 | 99.91% | 1 | 7528.99 | 35711.46 | 12.967 | 99.94% | 99.98% | `{}` |
| filetypes/rar† | or_general_primary | 3074 | 23 | 99.84% | 1 | 4347826.09 | 19020396.67 | 12.967 | 99.90% | 99.81% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf† | specialist_primary_with_escape | 26030 | 172691 | 99.68% | 1 | 579.07 | 2746.99 | 12.967 | 99.84% | 99.96% | `{"filegroups/native": 1.8842584829549254, "filetypes/elf": 2.4251119927052858, "general": 4.356314433036355}` |
| filetypes/rtf | joint_or_at_fp_1 | 867 | 152 | 99.54% | 0 | 0.00 | 1951581.69 | 0.000 | 99.77% | 99.61% | `{"filegroups/documents": 0.5023481845855713, "filetypes/rtf": 0.279514342546463, "general": 2.4759867191314697}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 12351 | 99.47% | 0 | 0.00 | 24252.04 | 0.000 | 99.74% | 99.99% | `{"filegroups/config": 5.567516326904297, "filetypes/pkg_info": 1.882063627243042, "general": 1.8706634044647217}` |
| filetypes/lnk† | max_rule | 607 | 151 | 99.18% | 1 | 662251.66 | 3102953.12 | 12.967 | 99.50% | 99.21% | `{"filegroups/config": 4.948568476947374, "filetypes/lnk": 4.948568476947374, "general": 4.948568476947374}` |
| filetypes/package.json† | max_rule | 1448 | 161623 | 99.17% | 1 | 618.72 | 2935.11 | 12.967 | 99.55% | 99.99% | `{"filegroups/config": 7.3733222560716465, "filetypes/package.json": 7.3733222560716465, "general": 7.3733222560716465}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4418 | 99.00% | 1 | 22634.68 | 107330.35 | 12.967 | 99.50% | 99.16% | `{}` |
| filetypes/ooxml | joint_or_at_fp_1 | 8441 | 1114 | 98.90% | 1 | 89766.61 | 425125.72 | 12.967 | 99.44% | 99.02% | `{"filegroups/documents": 4.443470478057861, "filetypes/ooxml": 1.0844043493270874, "general": 5.550412178039551}` |
| filetypes/java_class† | max_rule | 1712 | 207537 | 98.83% | 1 | 481.84 | 2285.77 | 12.967 | 99.38% | 99.99% | `{"filegroups/bytecode": 8.57983419671652, "filetypes/java_class": 8.57983419671652, "general": 8.57983419671652}` |
| filetypes/cab† | specialist_primary_with_escape | 166 | 47 | 98.80% | 1 | 2127659.57 | 9700098.59 | 12.967 | 99.09% | 98.59% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/ole_doc | joint_or_at_fp_1 | 11079 | 3404 | 98.68% | 1 | 29377.20 | 139284.86 | 12.967 | 99.33% | 98.99% | `{"filegroups/documents": 4.3906426429748535, "filetypes/ole_doc": 2.437746524810791, "general": 5.115828990936279}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 90886 | 98.47% | 1 | 1100.28 | 5219.47 | 12.967 | 99.19% | 99.98% | `{}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2266 | 98.44% | 0 | 0.00 | 132116.19 | 0.000 | 99.21% | 99.92% | `{"filegroups/native": 1.5167402029037476, "filetypes/static-lib": 0.43263816833496094, "general": 1.379189133644104}` |
| filetypes/batch | learned_blend_at_fp_1 | 22737 | 2857 | 97.59% | 1 | 35001.75 | 165934.81 | 12.967 | 98.78% | 97.85% | `{}` |
| filetypes/vbs | joint_or_at_fp_1 | 1823 | 888 | 97.48% | 1 | 112612.61 | 533094.15 | 12.967 | 98.69% | 98.27% | `{"filegroups/scripts": 6.089390754699707, "filetypes/vbs": 1.552855372428894, "general": 5.7235026359558105}` |
| filetypes/macho† | specialist_primary_with_escape | 836 | 15275 | 97.13% | 1 | 6546.64 | 31052.59 | 12.967 | 98.48% | 99.84% | `{"filegroups/native": 3.276096508531775, "filetypes/macho": 5.402097950826231, "general": 5.370212253485421}` |
| filetypes/gem† | max_rule | 330 | 16613 | 96.67% | 1 | 6019.38 | 28551.92 | 12.967 | 98.15% | 99.93% | `{"filegroups/archives": 2.3006200092852147, "filetypes/gem": 2.3006200092852147, "general": 2.3006200092852147}` |
| filetypes/html | learned_blend_at_fp_1 | 11791 | 123378 | 96.51% | 1 | 810.52 | 3844.93 | 12.967 | 98.22% | 99.70% | `{}` |
