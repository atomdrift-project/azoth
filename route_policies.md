# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `12322538073`
- Rows: 8395935 (399642 malware, 7996293 benign)

## FPR50 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/pkg_info | joint_or_at_fp_1 | 189 | 14113 | 100.00% | 1 | 7085.67 | 33608.98 | 12.506 | 99.74% | 99.99% | `{"filegroups/config": 6.322628974914551, "filetypes/pkg_info": -0.737973690032959, "general": 1.3560116291046143}` |
| filetypes/dex | learned_blend_at_fp_0 | 86 | 102 | 100.00% | 0 | 0.00 | 2894281.96 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 214 | 100.00% | 0 | 0.00 | 1390122.21 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 18 | 4873 | 100.00% | 0 | 0.00 | 61457.25 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 85 | 100.00% | 0 | 0.00 | 3463007.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1610 | 100.00% | 0 | 0.00 | 185897.32 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 138242 | 100.00% | 0 | 0.00 | 2167.00 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.815008669815566, "general": 8.135519874673365}` |
| filetypes/swift | calibrate_inherited | 3 | 7586 | 100.00% | 0 | 0.00 | 39482.48 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 39.62367938616199, "general": 8.135519874673365}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.958060245813257, "general": 8.135519874673365}` |
| filetypes/kotlin | learned_blend_at_fp_0 | 3374 | 13417 | 99.88% | 1 | 7453.23 | 35352.19 | 12.506 | 99.93% | 99.97% | `{}` |
| filetypes/rar† | or_general_primary | 3074 | 25 | 99.74% | 1 | 4000000.00 | 17612071.06 | 12.506 | 99.85% | 99.71% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf† | specialist_primary_with_escape | 26042 | 178572 | 99.56% | 1 | 560.00 | 2656.53 | 12.506 | 99.78% | 99.94% | `{"filegroups/native": 1.5354406440330166, "filetypes/elf": 3.9824952689043513, "general": 4.358038871803984}` |
| filetypes/rtf | joint_or_at_fp_1 | 867 | 153 | 99.54% | 0 | 0.00 | 1938950.73 | 0.000 | 99.77% | 99.61% | `{"filegroups/documents": 0.49173906445503235, "filetypes/rtf": 0.3196488916873932, "general": 2.116119623184204}` |
| filetypes/cab† | specialist_primary_with_escape | 166 | 49 | 99.40% | 1 | 2040816.33 | 9319247.14 | 12.506 | 99.40% | 99.07% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/lnk† | max_rule | 607 | 152 | 99.34% | 1 | 657894.74 | 3082790.02 | 12.506 | 99.59% | 99.34% | `{"filegroups/config": 5.919628448894565, "filetypes/lnk": 5.919628448894565, "general": 5.919628448894565}` |
| filetypes/ooxml | joint_or_at_fp_1 | 8441 | 1143 | 99.16% | 1 | 87489.06 | 414357.17 | 12.506 | 99.57% | 99.25% | `{"filegroups/documents": 4.860592842102051, "filetypes/ooxml": 0.695156991481781, "general": 5.824732780456543}` |
| filetypes/package.json† | max_rule | 1437 | 162643 | 99.03% | 1 | 614.84 | 2916.70 | 12.506 | 99.48% | 99.99% | `{"filegroups/config": 7.86031409588969, "filetypes/package.json": 7.86031409588969, "general": 7.86031409588969}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4475 | 99.00% | 1 | 22346.37 | 105963.81 | 12.506 | 99.49% | 99.16% | `{}` |
| filetypes/ole_doc | joint_or_at_fp_1 | 11079 | 3675 | 98.96% | 1 | 27210.88 | 129019.02 | 12.506 | 99.47% | 99.21% | `{"filegroups/documents": 3.147010087966919, "filetypes/ole_doc": 2.2189931869506836, "general": 4.981631278991699}` |
| filetypes/java_class† | max_rule | 1733 | 207867 | 98.67% | 1 | 481.08 | 2282.14 | 12.506 | 99.30% | 99.99% | `{"filegroups/bytecode": 8.774206283660531, "filetypes/java_class": 8.774206283660531, "general": 8.774206283660531}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2262 | 98.44% | 0 | 0.00 | 132349.66 | 0.000 | 99.21% | 99.92% | `{"filegroups/native": 1.9594694375991821, "filetypes/static-lib": 0.30509981513023376, "general": 1.713054895401001}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 137920 | 98.30% | 1 | 725.06 | 3439.53 | 12.506 | 99.10% | 99.98% | `{}` |
| filetypes/html | learned_blend_at_fp_0 | 11794 | 125314 | 97.76% | 1 | 798.00 | 3785.53 | 12.506 | 98.86% | 99.81% | `{}` |
| filetypes/vbs | joint_or_at_fp_0 | 1826 | 899 | 97.70% | 1 | 111234.71 | 526584.88 | 12.506 | 98.81% | 98.42% | `{"filegroups/scripts": 6.007932186126709, "filetypes/vbs": 1.9026174545288086, "general": 6.599764347076416}` |
| filetypes/batch† | max_rule | 22739 | 3168 | 97.65% | 1 | 31565.66 | 149654.75 | 12.506 | 98.81% | 97.93% | `{"filegroups/scripts": 7.869325117370492, "filetypes/batch": 7.869325117370492, "general": 7.869325117370492}` |
| filetypes/gem† | max_rule | 327 | 16872 | 96.33% | 1 | 5926.98 | 28113.67 | 12.506 | 97.98% | 99.92% | `{"filegroups/archives": 2.895632307448379, "filetypes/gem": 2.895632307448379, "general": 2.895632307448379}` |
| filetypes/7z† | max_rule | 1170 | 128 | 96.24% | 1 | 781250.00 | 3652382.51 | 12.506 | 98.04% | 96.53% | `{"filegroups/archives": 7.627358634418131, "filetypes/7z": 7.627358634418131, "general": 7.627358634418131}` |
| filetypes/lua | no_policy | 23 | 5826 | 95.65% | 0 | 0.00 | 51406.83 | 0.000 | 97.78% | 99.98% | `{}` |
| filetypes/macho† | specialist_primary_with_escape | 836 | 15760 | 95.33% | 1 | 6345.18 | 30097.09 | 12.506 | 97.55% | 99.76% | `{"filegroups/native": 3.4464294846952743, "filetypes/macho": 4.405093489341349, "general": 5.106437871795322}` |
| filetypes/json† | max_rule | 218 | 133340 | 94.95% | 1 | 749.96 | 3557.67 | 12.506 | 97.18% | 99.99% | `{"filegroups/config": 4.937581593289649, "filetypes/json": 4.937581593289649, "general": 4.937581593289649}` |

## FPR100 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/pkg_info | joint_or_at_fp_1 | 189 | 14113 | 100.00% | 1 | 7085.67 | 33608.98 | 12.506 | 99.74% | 99.99% | `{"filegroups/config": 6.322628974914551, "filetypes/pkg_info": -0.737973690032959, "general": 1.3560116291046143}` |
| filetypes/dex | learned_blend_at_fp_0 | 86 | 102 | 100.00% | 0 | 0.00 | 2894281.96 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 214 | 100.00% | 0 | 0.00 | 1390122.21 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 18 | 4873 | 100.00% | 0 | 0.00 | 61457.25 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 85 | 100.00% | 0 | 0.00 | 3463007.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1610 | 100.00% | 0 | 0.00 | 185897.32 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 138242 | 100.00% | 0 | 0.00 | 2167.00 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.691584761947325, "general": 7.352274798100733}` |
| filetypes/swift | calibrate_inherited | 3 | 7586 | 100.00% | 0 | 0.00 | 39482.48 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 37.263878150773, "general": 7.352274798100733}` |
| filetypes/pub | calibrate_inherited | 2 | 19 | 100.00% | 0 | 0.00 | 14586850.33 | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.85654976137558, "general": 7.352274798100733}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 5.85654976137558, "general": 7.352274798100733}` |
| filetypes/kotlin | learned_blend_at_fp_0 | 3374 | 13417 | 99.88% | 1 | 7453.23 | 35352.19 | 12.506 | 99.93% | 99.97% | `{}` |
| filetypes/rar† | or_general_primary | 3074 | 25 | 99.74% | 1 | 4000000.00 | 17612071.06 | 12.506 | 99.85% | 99.71% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf† | specialist_primary_with_escape | 26042 | 178572 | 99.56% | 1 | 560.00 | 2656.53 | 12.506 | 99.78% | 99.94% | `{"filegroups/native": 1.5233350550015374, "filetypes/elf": 3.82209052824998, "general": 4.3401121345639275}` |
| filetypes/rtf | joint_or_at_fp_1 | 867 | 153 | 99.54% | 0 | 0.00 | 1938950.73 | 0.000 | 99.77% | 99.61% | `{"filegroups/documents": 0.49173906445503235, "filetypes/rtf": 0.3196488916873932, "general": 2.116119623184204}` |
| filetypes/cab† | specialist_primary_with_escape | 166 | 49 | 99.40% | 1 | 2040816.33 | 9319247.14 | 12.506 | 99.40% | 99.07% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/lnk† | max_rule | 607 | 152 | 99.34% | 1 | 657894.74 | 3082790.02 | 12.506 | 99.59% | 99.34% | `{"filegroups/config": 5.919492045221032, "filetypes/lnk": 5.919492045221032, "general": 5.919492045221032}` |
| filetypes/ooxml | joint_or_at_fp_1 | 8441 | 1143 | 99.16% | 1 | 87489.06 | 414357.17 | 12.506 | 99.57% | 99.25% | `{"filegroups/documents": 4.860592842102051, "filetypes/ooxml": 0.695156991481781, "general": 5.824732780456543}` |
| filetypes/package.json† | max_rule | 1437 | 162643 | 99.03% | 1 | 614.84 | 2916.70 | 12.506 | 99.48% | 99.99% | `{"filegroups/config": 7.683665237249023, "filetypes/package.json": 7.683665237249023, "general": 7.683665237249023}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4475 | 99.00% | 1 | 22346.37 | 105963.81 | 12.506 | 99.49% | 99.16% | `{}` |
| filetypes/ole_doc | joint_or_at_fp_1 | 11079 | 3675 | 98.96% | 1 | 27210.88 | 129019.02 | 12.506 | 99.47% | 99.21% | `{"filegroups/documents": 3.147010087966919, "filetypes/ole_doc": 2.2189931869506836, "general": 4.981631278991699}` |
| filetypes/java_class† | max_rule | 1733 | 207867 | 98.67% | 1 | 481.08 | 2282.14 | 12.506 | 99.30% | 99.99% | `{"filegroups/bytecode": 8.604286215419608, "filetypes/java_class": 8.604286215419608, "general": 8.604286215419608}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2262 | 98.44% | 0 | 0.00 | 132349.66 | 0.000 | 99.21% | 99.92% | `{"filegroups/native": 1.9594694375991821, "filetypes/static-lib": 0.30509981513023376, "general": 1.713054895401001}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1177 | 137920 | 98.30% | 1 | 725.06 | 3439.53 | 12.506 | 99.10% | 99.98% | `{}` |
| filetypes/html | learned_blend_at_fp_0 | 11794 | 125314 | 97.76% | 1 | 798.00 | 3785.53 | 12.506 | 98.86% | 99.81% | `{}` |
| filetypes/vbs | joint_or_at_fp_0 | 1826 | 899 | 97.70% | 1 | 111234.71 | 526584.88 | 12.506 | 98.81% | 98.42% | `{"filegroups/scripts": 6.007932186126709, "filetypes/vbs": 1.9026174545288086, "general": 6.599764347076416}` |
| filetypes/batch† | max_rule | 22739 | 3168 | 97.65% | 1 | 31565.66 | 149654.75 | 12.506 | 98.81% | 97.93% | `{"filegroups/scripts": 7.869254630881921, "filetypes/batch": 7.869254630881921, "general": 7.869254630881921}` |
| filetypes/gem† | max_rule | 327 | 16872 | 96.33% | 1 | 5926.98 | 28113.67 | 12.506 | 97.98% | 99.92% | `{"filegroups/archives": 2.883583913658762, "filetypes/gem": 2.883583913658762, "general": 2.883583913658762}` |
| filetypes/7z† | max_rule | 1170 | 128 | 96.24% | 1 | 781250.00 | 3652382.51 | 12.506 | 98.04% | 96.53% | `{"filegroups/archives": 7.627001231064913, "filetypes/7z": 7.627001231064913, "general": 7.627001231064913}` |
| filetypes/lua | no_policy | 23 | 5826 | 95.65% | 0 | 0.00 | 51406.83 | 0.000 | 97.78% | 99.98% | `{}` |
| filetypes/macho† | specialist_primary_with_escape | 836 | 15760 | 95.33% | 1 | 6345.18 | 30097.09 | 12.506 | 97.55% | 99.76% | `{"filegroups/native": 3.4202156790783325, "filetypes/macho": 4.380892610853316, "general": 5.092517979518408}` |
