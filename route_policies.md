# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `11789948121`
- Rows: 2554984 (387079 malware, 2167905 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/mp3 | no_policy | 16 | 57 | 100.00% | 0 | 0.00 | 5119948.37 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 136 | 100.00% | 0 | 0.00 | 2178661.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.450454498880176, "general": 7.923167756438737}` |
| filetypes/applescript | no_policy | 11 | 73 | 100.00% | 0 | 0.00 | 4020679.43 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 777 | 100.00% | 0 | 0.00 | 384808.84 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 743 | 100.00% | 0 | 0.00 | 402382.38 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/kotlin† | max_rule | 3372 | 6726 | 99.85% | 1 | 14867.68 | 70510.62 | 46.127 | 99.91% | 99.94% | `{"filegroups/source": 7.517424865197515, "filetypes/kotlin": 7.517424865197515, "general": 7.517424865197515}` |
| filetypes/elf | joint_or_at_fp_1 | 25419 | 106864 | 99.49% | 1 | 935.77 | 4439.08 | 46.127 | 99.74% | 99.90% | `{"filegroups/native": 1.6314959526062012, "filetypes/elf": 3.5267233848571777, "general": 6.231281280517578}` |
| filetypes/cab† | specialist_primary_with_escape | 111 | 16 | 99.10% | 1 | 6250000.00 | 26395739.73 | 46.127 | 99.10% | 98.43% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/package.json† | max_rule | 1433 | 9396 | 99.09% | 1 | 10642.83 | 50478.07 | 46.127 | 99.51% | 99.87% | `{"filegroups/config": 6.726568656448677, "filetypes/package.json": 6.726568656448677, "general": 6.726568656448677}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22284 | 3462 | 98.73% | 1 | 28885.04 | 136952.64 | 46.127 | 99.36% | 98.90% | `{}` |
| filetypes/rar† | or_general_primary | 2985 | 10 | 98.69% | 1 | 10000000.00 | 39416330.24 | 46.127 | 99.33% | 98.66% | `{"filegroups/archives": null, "general": null}` |
| filetypes/batch† | max_rule | 22599 | 1062 | 98.36% | 1 | 94161.96 | 445904.99 | 46.127 | 99.17% | 98.43% | `{"filegroups/scripts": 6.858735043706987, "filetypes/batch": 6.858735043706987, "general": 6.858735043706987}` |
| filetypes/ole_doc† | max_rule | 11019 | 3086 | 97.75% | 1 | 32404.41 | 153628.90 | 46.127 | 98.86% | 98.23% | `{"filegroups/documents": 5.075783353196443, "filetypes/ole_doc": 5.075783353196443, "general": 5.075783353196443}` |
| filetypes/json | learned_blend_at_fp_0 | 208 | 41029 | 97.60% | 1 | 2437.30 | 11561.70 | 46.127 | 98.54% | 99.99% | `{}` |
| filetypes/7z† | max_rule | 1138 | 69 | 97.54% | 1 | 1449275.36 | 6691432.89 | 46.127 | 98.71% | 97.60% | `{"filegroups/archives": 4.170243923769928, "filetypes/7z": 4.170243923769928, "general": 4.170243923769928}` |
| filetypes/java_class† | max_rule | 1636 | 186211 | 97.49% | 1 | 537.03 | 2547.55 | 46.127 | 98.70% | 99.98% | `{"filegroups/bytecode": 9.089838341359101, "filetypes/java_class": 9.089838341359101, "general": 9.089838341359101}` |
| filetypes/lnk | joint_or_at_fp_1 | 574 | 149 | 97.04% | 1 | 671140.94 | 3144081.01 | 46.127 | 98.41% | 97.51% | `{"filegroups/config": 5.705340385437012, "filetypes/lnk": -0.07109177857637405, "general": 3.390108585357666}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 686 | 96.85% | 1 | 145772.59 | 689641.29 | 46.127 | 98.39% | 97.07% | `{"filegroups/documents": 5.6723635036144255, "filetypes/ooxml": 4.09411466401558, "general": 6.358739773552892}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1169 | 25960 | 96.66% | 1 | 3852.08 | 18272.43 | 46.127 | 98.26% | 99.85% | `{}` |
| filetypes/vbs | learned_blend_at_fp_0 | 1771 | 563 | 96.10% | 1 | 177619.89 | 839808.29 | 46.127 | 97.99% | 97.00% | `{}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 128 | 1860 | 96.09% | 1 | 53763.44 | 254789.94 | 46.127 | 97.62% | 99.70% | `{}` |
| filetypes/powershell† | max_rule | 838 | 963 | 95.82% | 1 | 103842.16 | 491656.61 | 46.127 | 97.81% | 98.00% | `{"filegroups/scripts": 4.914888776911716, "filetypes/powershell": 4.914888776911716, "general": 4.914888776911716}` |
| filetypes/gem | joint_or_at_fp_0 | 329 | 16366 | 95.74% | 1 | 6110.23 | 28982.78 | 46.127 | 97.67% | 99.91% | `{"filegroups/archives": 3.155397653579712, "filetypes/gem": 3.223450183868408, "general": 2.540372371673584}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 186 | 2175 | 95.70% | 1 | 45977.01 | 217921.09 | 46.127 | 97.53% | 99.62% | `{"filegroups/config": 4.456462860107422, "filetypes/pkg_info": 0.04589139297604561, "general": 0.6681766510009766}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 24027 | 95.19% | 0 | 0.00 | 12467.41 | 0.000 | 97.54% | 99.92% | `{}` |
| filetypes/xpi | no_policy | 17 | 753 | 94.12% | 0 | 0.00 | 397049.28 | 0.000 | 96.97% | 99.87% | `{}` |
| filetypes/macho | joint_or_at_fp_1 | 729 | 4441 | 93.83% | 1 | 22517.45 | 106774.72 | 46.127 | 96.75% | 99.11% | `{"filegroups/native": 2.5807905197143555, "filetypes/macho": 1.9903852939605713, "general": 4.483453273773193}` |
| filetypes/rtf† | max_rule | 865 | 126 | 93.64% | 1 | 793650.79 | 3709497.07 | 46.127 | 96.66% | 94.35% | `{"filegroups/documents": 2.662028441899212, "filetypes/rtf": 2.662028441899212, "general": 2.662028441899212}` |
| filetypes/javascript† | max_rule | 16995 | 234333 | 93.38% | 1 | 426.74 | 2024.40 | 46.127 | 96.57% | 99.55% | `{"filegroups/scripts": 8.55533072310876, "filetypes/javascript": 8.55533072310876, "general": 8.55533072310876}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/mp3 | no_policy | 16 | 57 | 100.00% | 0 | 0.00 | 5119948.37 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 136 | 100.00% | 0 | 0.00 | 2178661.06 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 4.42834095171164, "general": 7.666626822198045}` |
| filetypes/applescript | no_policy | 11 | 73 | 100.00% | 0 | 0.00 | 4020679.43 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/composer | no_policy | 10 | 777 | 100.00% | 0 | 0.00 | 384808.84 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/groovy | no_policy | 9 | 743 | 100.00% | 0 | 0.00 | 402382.38 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/kotlin† | max_rule | 3372 | 6726 | 99.85% | 1 | 14867.68 | 70510.62 | 46.127 | 99.91% | 99.94% | `{"filegroups/source": 7.508826386280062, "filetypes/kotlin": 7.508826386280062, "general": 7.508826386280062}` |
| filetypes/elf | joint_or_at_fp_1 | 25419 | 106864 | 99.49% | 1 | 935.77 | 4439.08 | 46.127 | 99.74% | 99.90% | `{"filegroups/native": 1.6314959526062012, "filetypes/elf": 3.5267233848571777, "general": 6.231281280517578}` |
| filetypes/cab† | specialist_primary_with_escape | 111 | 16 | 99.10% | 1 | 6250000.00 | 26395739.73 | 46.127 | 99.10% | 98.43% | `{"filegroups/archives": null, "filetypes/cab": null, "general": null}` |
| filetypes/package.json† | max_rule | 1433 | 9396 | 99.09% | 1 | 10642.83 | 50478.07 | 46.127 | 99.51% | 99.87% | `{"filegroups/config": 6.718959928205613, "filetypes/package.json": 6.718959928205613, "general": 6.718959928205613}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22284 | 3462 | 98.73% | 1 | 28885.04 | 136952.64 | 46.127 | 99.36% | 98.90% | `{}` |
| filetypes/rar† | or_general_primary | 2985 | 10 | 98.69% | 1 | 10000000.00 | 39416330.24 | 46.127 | 99.33% | 98.66% | `{"filegroups/archives": null, "general": null}` |
| filetypes/batch† | max_rule | 22599 | 1062 | 98.36% | 1 | 94161.96 | 445904.99 | 46.127 | 99.17% | 98.43% | `{"filegroups/scripts": 6.858726734748887, "filetypes/batch": 6.858726734748887, "general": 6.858726734748887}` |
| filetypes/ole_doc† | max_rule | 11019 | 3086 | 97.75% | 1 | 32404.41 | 153628.90 | 46.127 | 98.86% | 98.23% | `{"filegroups/documents": 5.075526453110237, "filetypes/ole_doc": 5.075526453110237, "general": 5.075526453110237}` |
| filetypes/json | learned_blend_at_fp_0 | 208 | 41029 | 97.60% | 1 | 2437.30 | 11561.70 | 46.127 | 98.54% | 99.99% | `{}` |
| filetypes/7z† | max_rule | 1138 | 69 | 97.54% | 1 | 1449275.36 | 6691432.89 | 46.127 | 98.71% | 97.60% | `{"filegroups/archives": 4.17015799151218, "filetypes/7z": 4.17015799151218, "general": 4.17015799151218}` |
| filetypes/java_class† | max_rule | 1636 | 186211 | 97.49% | 1 | 537.03 | 2547.55 | 46.127 | 98.70% | 99.98% | `{"filegroups/bytecode": 9.023198580529682, "filetypes/java_class": 9.023198580529682, "general": 9.023198580529682}` |
| filetypes/lnk | joint_or_at_fp_1 | 574 | 149 | 97.04% | 1 | 671140.94 | 3144081.01 | 46.127 | 98.41% | 97.51% | `{"filegroups/config": 5.705340385437012, "filetypes/lnk": -0.07109177857637405, "general": 3.390108585357666}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8441 | 686 | 96.85% | 1 | 145772.59 | 689641.29 | 46.127 | 98.39% | 97.07% | `{"filegroups/documents": 5.671433240757273, "filetypes/ooxml": 4.093557126986257, "general": 6.358356893141635}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1169 | 25960 | 96.66% | 1 | 3852.08 | 18272.43 | 46.127 | 98.26% | 99.85% | `{}` |
| filetypes/vbs | learned_blend_at_fp_0 | 1771 | 563 | 96.10% | 1 | 177619.89 | 839808.29 | 46.127 | 97.99% | 97.00% | `{}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 128 | 1860 | 96.09% | 1 | 53763.44 | 254789.94 | 46.127 | 97.62% | 99.70% | `{}` |
| filetypes/powershell† | max_rule | 838 | 963 | 95.82% | 1 | 103842.16 | 491656.61 | 46.127 | 97.81% | 98.00% | `{"filegroups/scripts": 4.91479823476066, "filetypes/powershell": 4.91479823476066, "general": 4.91479823476066}` |
| filetypes/gem | joint_or_at_fp_0 | 329 | 16366 | 95.74% | 1 | 6110.23 | 28982.78 | 46.127 | 97.67% | 99.91% | `{"filegroups/archives": 3.155397653579712, "filetypes/gem": 3.223450183868408, "general": 2.540372371673584}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 186 | 2175 | 95.70% | 1 | 45977.01 | 217921.09 | 46.127 | 97.53% | 99.62% | `{"filegroups/config": 4.456462860107422, "filetypes/pkg_info": 0.04589139297604561, "general": 0.6681766510009766}` |
| filetypes/java | learned_blend_at_fp_0 | 416 | 24027 | 95.19% | 0 | 0.00 | 12467.41 | 0.000 | 97.54% | 99.92% | `{}` |
| filetypes/xpi | no_policy | 17 | 753 | 94.12% | 0 | 0.00 | 397049.28 | 0.000 | 96.97% | 99.87% | `{}` |
| filetypes/macho | joint_or_at_fp_1 | 729 | 4441 | 93.83% | 1 | 22517.45 | 106774.72 | 46.127 | 96.75% | 99.11% | `{"filegroups/native": 2.5807905197143555, "filetypes/macho": 1.9903852939605713, "general": 4.483453273773193}` |
| filetypes/rtf† | max_rule | 865 | 126 | 93.64% | 1 | 793650.79 | 3709497.07 | 46.127 | 96.66% | 94.35% | `{"filegroups/documents": 2.661953646863768, "filetypes/rtf": 2.661953646863768, "general": 2.661953646863768}` |
| filetypes/javascript† | max_rule | 16995 | 234333 | 93.38% | 1 | 426.74 | 2024.40 | 46.127 | 96.57% | 99.55% | `{"filegroups/scripts": 8.029915618029603, "filetypes/javascript": 8.029915618029603, "general": 8.029915618029603}` |
