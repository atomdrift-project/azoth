# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `12208630552`
- Rows: 7812106 (399419 malware, 7412687 benign)

## FPR50 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 11465 | 100.00% | 1 | 8722.20 | 41370.17 | 13.490 | 99.74% | 99.99% | `{"filegroups/config": 6.784509181976318, "filetypes/pkg_info": -0.6469951868057251, "general": 0.6681766510009766}` |
| filetypes/dex | learned_blend_at_fp_1 | 85 | 93 | 100.00% | 0 | 0.00 | 3169888.90 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 207 | 100.00% | 0 | 0.00 | 1436791.86 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 308 | 100.00% | 0 | 0.00 | 967925.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 14 | 963 | 100.00% | 0 | 0.00 | 310599.95 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 84 | 100.00% | 0 | 0.00 | 3503503.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1552 | 100.00% | 0 | 0.00 | 192837.82 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 136592 | 100.00% | 0 | 0.00 | 2193.17 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.731606208066123, "general": 6.722989258324792}` |
| filetypes/swift | calibrate_inherited | 3 | 7417 | 100.00% | 0 | 0.00 | 40381.92 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 15.499679564810364, "general": 6.722989258324792}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 6.66589143162131, "general": 6.722989258324792}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 13073 | 99.85% | 1 | 7649.35 | 36282.30 | 13.490 | 99.91% | 99.96% | `{"filegroups/source": 8.304359584417703, "filetypes/kotlin": 0.9652994099954979, "general": 2.528427713576444}` |
| filetypes/rar† | or_general_primary | 3073 | 22 | 99.74% | 1 | 4545454.55 | 19812213.16 | 13.490 | 99.85% | 99.71% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf | joint_or_at_fp_1 | 26028 | 171475 | 99.64% | 1 | 583.18 | 2766.47 | 13.490 | 99.82% | 99.95% | `{"filegroups/native": 1.6173280477523804, "filetypes/elf": 2.645007610321045, "general": 3.7141759395599365}` |
| filetypes/rtf† | max_rule | 867 | 150 | 99.54% | 1 | 666666.67 | 3123381.69 | 13.490 | 99.71% | 99.51% | `{"filegroups/documents": 0.7692116674104154, "filetypes/rtf": 0.7692116674104154, "general": 0.7692116674104154}` |
| filetypes/cab† | specialist_primary_with_escape | 151 | 46 | 99.34% | 1 | 2173913.04 | 9902431.68 | 13.490 | 99.34% | 98.98% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/package.json | joint_or_at_fp_1 | 1448 | 157303 | 99.24% | 1 | 635.72 | 3015.71 | 13.490 | 99.58% | 99.99% | `{"filegroups/config": 5.116630554199219, "filetypes/package.json": 9.35765266418457, "general": 5.079655647277832}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4264 | 98.96% | 1 | 23452.16 | 111205.03 | 13.490 | 99.48% | 99.13% | `{}` |
| filetypes/ooxml† | max_rule | 8441 | 1072 | 98.86% | 1 | 93283.58 | 441752.69 | 13.490 | 99.42% | 98.98% | `{"filegroups/documents": 5.3903976640512035, "filetypes/ooxml": 5.3903976640512035, "general": 5.3903976640512035}` |
| filetypes/java_class† | max_rule | 1712 | 207278 | 98.77% | 1 | 482.44 | 2288.63 | 13.490 | 99.35% | 99.99% | `{"filegroups/bytecode": 8.762725017814546, "filetypes/java_class": 8.762725017814546, "general": 8.762725017814546}` |
| filetypes/ole_doc | joint_or_at_fp_0 | 11060 | 3379 | 98.62% | 1 | 29594.55 | 140314.81 | 13.490 | 99.30% | 98.93% | `{"filegroups/documents": 5.2390851974487305, "filetypes/ole_doc": 2.7142040729522705, "general": 4.9680681228637695}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2270 | 98.44% | 1 | 44052.86 | 208808.56 | 13.490 | 98.82% | 99.87% | `{"filegroups/native": 1.5799862146377563, "filetypes/static-lib": 0.5671178102493286, "general": 0.9150580167770386}` |
| filetypes/lnk | learned_blend_at_fp_0 | 607 | 151 | 98.19% | 1 | 662251.66 | 3102953.12 | 13.490 | 99.00% | 98.42% | `{}` |
| filetypes/batch | learned_blend_at_fp_1 | 22735 | 2651 | 97.94% | 1 | 37721.61 | 178819.92 | 13.490 | 98.96% | 98.15% | `{}` |
| filetypes/ruby | learned_blend_at_fp_0 | 1177 | 89797 | 97.88% | 1 | 1113.62 | 5282.77 | 13.490 | 98.88% | 99.97% | `{}` |
| filetypes/7z† | specialist_primary_with_escape | 1168 | 110 | 97.35% | 1 | 909090.91 | 4239904.70 | 13.490 | 98.61% | 97.50% | `{"filegroups/archives": 4.494028098251064, "filetypes/7z": 2.161016614378073, "general": 5.9945460412786655}` |
| filetypes/vbs† | max_rule | 1823 | 875 | 97.20% | 1 | 114285.71 | 540997.46 | 13.490 | 98.55% | 98.07% | `{"filegroups/scripts": 5.221178436294991, "filetypes/vbs": 5.221178436294991, "general": 5.221178436294991}` |
| filetypes/json† | max_rule | 218 | 118781 | 96.79% | 1 | 841.89 | 3993.73 | 13.490 | 98.14% | 99.99% | `{"filegroups/config": 7.317270067308133, "filetypes/json": 7.317270067308133, "general": 7.317270067308133}` |
| filetypes/gem | learned_blend_at_fp_1 | 330 | 16608 | 96.67% | 1 | 6021.19 | 28560.51 | 13.490 | 98.15% | 99.93% | `{}` |
| filetypes/java | learned_blend_at_fp_1 | 419 | 42291 | 96.18% | 1 | 2364.57 | 11216.70 | 13.490 | 97.93% | 99.96% | `{}` |
| filetypes/lua | no_policy | 24 | 5668 | 95.83% | 0 | 0.00 | 52839.46 | 0.000 | 97.87% | 99.98% | `{}` |

## FPR100 Hostile

False-positive-rate levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): FPR0 allows zero observed calibration FPs; FPR*L*, for positive *L*, allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/pkg_info | joint_or_at_fp_1 | 190 | 11465 | 100.00% | 1 | 8722.20 | 41370.17 | 13.490 | 99.74% | 99.99% | `{"filegroups/config": 6.784509181976318, "filetypes/pkg_info": -0.6469951868057251, "general": 0.6681766510009766}` |
| filetypes/dex | learned_blend_at_fp_1 | 85 | 93 | 100.00% | 0 | 0.00 | 3169888.90 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/applescript | no_policy | 23 | 207 | 100.00% | 0 | 0.00 | 1436791.86 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 308 | 100.00% | 0 | 0.00 | 967925.50 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 14 | 963 | 100.00% | 0 | 0.00 | 310599.95 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | no_policy | 12 | 84 | 100.00% | 0 | 0.00 | 3503503.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 10 | 1552 | 100.00% | 0 | 0.00 | 192837.82 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 4 | 136592 | 100.00% | 0 | 0.00 | 2193.17 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.65519366778207, "general": 6.5848682430707335}` |
| filetypes/swift | calibrate_inherited | 3 | 7417 | 100.00% | 0 | 0.00 | 40381.92 | 0.000 | 100.00% | 100.00% | `{"filegroups/source": 12.925717114845844, "general": 6.5848682430707335}` |
| filetypes/rpa | calibrate_inherited | 1 | 0 | 100.00% | 0 | — | — | 0.000 | 100.00% | 100.00% | `{"filegroups/archives": 6.431115923525735, "general": 6.5848682430707335}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 13073 | 99.85% | 1 | 7649.35 | 36282.30 | 13.490 | 99.91% | 99.96% | `{"filegroups/source": 8.298137732170428, "filetypes/kotlin": 0.9609077316005328, "general": 2.522471964443634}` |
| filetypes/rar† | or_general_primary | 3073 | 22 | 99.74% | 1 | 4545454.55 | 19812213.16 | 13.490 | 99.85% | 99.71% | `{"filegroups/archives": null, "general": null}` |
| filetypes/elf | joint_or_at_fp_1 | 26028 | 171475 | 99.64% | 1 | 583.18 | 2766.47 | 13.490 | 99.82% | 99.95% | `{"filegroups/native": 1.6173280477523804, "filetypes/elf": 2.645007610321045, "general": 3.7141759395599365}` |
| filetypes/rtf† | max_rule | 867 | 150 | 99.54% | 1 | 666666.67 | 3123381.69 | 13.490 | 99.71% | 99.51% | `{"filegroups/documents": 0.7691311033526612, "filetypes/rtf": 0.7691311033526612, "general": 0.7691311033526612}` |
| filetypes/cab† | specialist_primary_with_escape | 151 | 46 | 99.34% | 1 | 2173913.04 | 9902431.68 | 13.490 | 99.34% | 98.98% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/package.json | joint_or_at_fp_1 | 1448 | 157303 | 99.24% | 1 | 635.72 | 3015.71 | 13.490 | 99.58% | 99.99% | `{"filegroups/config": 5.116630554199219, "filetypes/package.json": 9.35765266418457, "general": 5.079655647277832}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22294 | 4264 | 98.96% | 1 | 23452.16 | 111205.03 | 13.490 | 99.48% | 99.13% | `{}` |
| filetypes/ooxml† | max_rule | 8441 | 1072 | 98.86% | 1 | 93283.58 | 441752.69 | 13.490 | 99.42% | 98.98% | `{"filegroups/documents": 5.389571540109622, "filetypes/ooxml": 5.389571540109622, "general": 5.389571540109622}` |
| filetypes/java_class† | max_rule | 1712 | 207278 | 98.77% | 1 | 482.44 | 2288.63 | 13.490 | 99.35% | 99.99% | `{"filegroups/bytecode": 8.596144072619014, "filetypes/java_class": 8.596144072619014, "general": 8.596144072619014}` |
| filetypes/ole_doc | joint_or_at_fp_0 | 11060 | 3379 | 98.62% | 1 | 29594.55 | 140314.81 | 13.490 | 99.30% | 98.93% | `{"filegroups/documents": 5.2390851974487305, "filetypes/ole_doc": 2.7142040729522705, "general": 4.9680681228637695}` |
| filetypes/static-lib | joint_or_at_fp_1 | 128 | 2270 | 98.44% | 1 | 44052.86 | 208808.56 | 13.490 | 98.82% | 99.87% | `{"filegroups/native": 1.5799862146377563, "filetypes/static-lib": 0.5671178102493286, "general": 0.9150580167770386}` |
| filetypes/lnk | learned_blend_at_fp_0 | 607 | 151 | 98.19% | 1 | 662251.66 | 3102953.12 | 13.490 | 99.00% | 98.42% | `{}` |
| filetypes/batch | learned_blend_at_fp_1 | 22735 | 2651 | 97.94% | 1 | 37721.61 | 178819.92 | 13.490 | 98.96% | 98.15% | `{}` |
| filetypes/ruby | learned_blend_at_fp_0 | 1177 | 89797 | 97.88% | 1 | 1113.62 | 5282.77 | 13.490 | 98.88% | 99.97% | `{}` |
| filetypes/7z† | specialist_primary_with_escape | 1168 | 110 | 97.35% | 1 | 909090.91 | 4239904.70 | 13.490 | 98.61% | 97.50% | `{"filegroups/archives": 4.493978477922477, "filetypes/7z": 2.1609457324411427, "general": 5.994104854475859}` |
| filetypes/vbs† | max_rule | 1823 | 875 | 97.20% | 1 | 114285.71 | 540997.46 | 13.490 | 98.55% | 98.07% | `{"filegroups/scripts": 5.2210995490563015, "filetypes/vbs": 5.2210995490563015, "general": 5.2210995490563015}` |
| filetypes/json† | max_rule | 218 | 118781 | 96.79% | 1 | 841.89 | 3993.73 | 13.490 | 98.14% | 99.99% | `{"filegroups/config": 6.998972199001196, "filetypes/json": 6.998972199001196, "general": 6.998972199001196}` |
| filetypes/gem | learned_blend_at_fp_1 | 330 | 16608 | 96.67% | 1 | 6021.19 | 28560.51 | 13.490 | 98.15% | 99.93% | `{}` |
| filetypes/java | learned_blend_at_fp_1 | 419 | 42291 | 96.18% | 1 | 2364.57 | 11216.70 | 13.490 | 97.93% | 99.96% | `{}` |
| filetypes/lua | no_policy | 24 | 5668 | 95.83% | 0 | 0.00 | 52839.46 | 0.000 | 97.87% | 99.98% | `{}` |
