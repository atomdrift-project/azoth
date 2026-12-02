# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `11256664438`
- Rows: 2451875 (378648 malware, 2073227 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/ne† | or_general_primary | 50 | 3 | 100.00% | 1 | 33333333.33 | 86464963.78 | 48.234 | 99.01% | 98.11% | `{"filegroups/native": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/mp3 | no_policy | 16 | 56 | 100.00% | 0 | 0.00 | 5208952.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 128 | 100.00% | 0 | 0.00 | 2313240.53 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9960251070253074, "general": 0.9995744417300346}` |
| filetypes/groovy | no_policy | 9 | 741 | 100.00% | 0 | 0.00 | 403466.24 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 2 | 60430 | 100.00% | 0 | 0.00 | 4957.24 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9960251070253074, "general": 0.9995744417300346}` |
| filetypes/pbxproj | calibrate_inherited | 1 | 8 | 100.00% | 0 | 0.00 | 31234397.81 | 0.000 | 100.00% | 100.00% | `{"filegroups/build": 0.7900138959390964, "general": 0.9995744417300346}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 6760 | 99.82% | 1 | 14792.90 | 70156.08 | 48.234 | 99.90% | 99.93% | `{"filegroups/source": 0.9991449362013204, "filetypes/kotlin": 0.9874171260811946, "general": 0.9882138450853385}` |
| filetypes/elf | joint_or_at_fp_1 | 25084 | 102381 | 99.51% | 1 | 976.74 | 4633.46 | 48.234 | 99.75% | 99.90% | `{"filegroups/historical_filetypes_elf_frozen": 0.9813887476921082, "filegroups/native": 0.9047781229019165, "filetypes/elf": 0.9646856188774109, "general": 0.995267927646637}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22288 | 3459 | 98.70% | 1 | 28910.09 | 137071.35 | 48.234 | 99.35% | 98.87% | `{}` |
| filetypes/batch† | specialist_primary_with_escape | 22561 | 1061 | 98.67% | 1 | 94250.71 | 446324.51 | 48.234 | 99.33% | 98.72% | `{"filegroups/scripts": 0.9970404462124475, "filetypes/batch": 0.9537687547744471, "general": 0.9963235596234664}` |
| filetypes/rar† | or_general_primary | 2892 | 10 | 98.65% | 1 | 10000000.00 | 39416330.24 | 48.234 | 99.30% | 98.62% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/cab | max_rule | 112 | 15 | 98.21% | 1 | 6666666.67 | 27939619.36 | 48.234 | 98.65% | 97.64% | `{}` |
| filetypes/ooxml† | max_rule | 8444 | 677 | 98.16% | 1 | 147710.49 | 698784.01 | 48.234 | 99.07% | 98.29% | `{"filegroups/documents": 0.9950413039409396, "filetypes/ooxml": 0.9950413039409396, "general": 0.9950413039409396}` |
| filetypes/ole_doc† | max_rule | 10987 | 3078 | 97.97% | 1 | 32488.63 | 154027.95 | 48.234 | 98.97% | 98.41% | `{"filegroups/documents": 0.9955590890836338, "filetypes/ole_doc": 0.9955590890836338, "general": 0.9955590890836338}` |
| filetypes/lnk† | max_rule | 570 | 150 | 97.72% | 1 | 666666.67 | 3123381.69 | 48.234 | 98.76% | 98.06% | `{"filegroups/config": 0.9988170522220128, "filegroups/filetypes_lnk_oct26": 0.9988170522220128, "filegroups/lnk_general_layout_recovery": 0.9988170522220128, "filegroups/lnk_recovered": 0.9988170522220128, "filetypes/lnk": 0.9988170522220128, "general": 0.9988170522220128}` |
| filetypes/7z† | max_rule | 1130 | 68 | 97.43% | 1 | 1470588.24 | 6787136.33 | 48.234 | 98.66% | 97.50% | `{"filegroups/archives": 0.9681245965275446, "filetypes/7z": 0.9681245965275446, "general": 0.9681245965275446}` |
| filetypes/vbs† | max_rule | 1757 | 565 | 97.38% | 1 | 176991.15 | 836845.37 | 48.234 | 98.65% | 97.98% | `{"filegroups/code_pooled_recovery": 0.9990850125630573, "filegroups/scripts": 0.9990850125630573, "filegroups/vbs_hnm_recovery": 0.9990850125630573, "filetypes/vbs": 0.9990850125630573, "general": 0.9990850125630573}` |
| filetypes/html | joint_or_at_fp_1 | 11736 | 59309 | 96.36% | 1 | 1686.08 | 7998.31 | 48.234 | 98.14% | 99.40% | `{"filegroups/documents": 0.9993305802345276, "filegroups/historical_filegroups_documents_frozen": 0.9527536630630493, "filegroups/historical_filetypes_html_frozen": 0.9733124375343323, "filegroups/html_benign_weight_recovery": 0.9956848621368408, "filegroups/html_general_layout_recovery": 0.9970718622207642, "filegroups/html_hnm_recovery": 0.9312760829925537, "filegroups/nightly_filetypes_html_frozen": 0.9876369833946228, "filetypes/html": 0.9960888624191284, "general": 0.9776138067245483}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1905 | 96.12% | 1 | 52493.44 | 248777.19 | 48.234 | 97.64% | 99.71% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 188 | 2079 | 95.74% | 1 | 48100.05 | 227974.76 | 48.234 | 97.56% | 99.60% | `{"filegroups/config": 0.9851402044296265, "filetypes/pkg_info": 0.9199722409248352, "general": 0.5688101053237915}` |
| filetypes/gem | joint_or_at_fp_0 | 328 | 16210 | 95.73% | 1 | 6169.03 | 29261.67 | 48.234 | 97.67% | 99.91% | `{"filegroups/archives": 0.9556777477264404, "filetypes/gem": 0.9553341269493103, "general": 0.8141842484474182}` |
| filetypes/json | joint_or_at_fp_1 | 216 | 40803 | 95.37% | 1 | 2450.80 | 11625.73 | 48.234 | 97.40% | 99.97% | `{"filegroups/config": 0.9263185858726501, "filegroups/json_general_layout_recovery": 0.9999882578849792, "filegroups/nightly_filegroups_config_frozen": 0.761475145816803, "filegroups/nightly_filetypes_json_frozen": 0.9651357531547546, "filetypes/json": 0.9466941952705383, "general": 0.850417971611023}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1170 | 25904 | 94.53% | 1 | 3860.41 | 18311.93 | 48.234 | 97.15% | 99.76% | `{}` |
| filetypes/pyproject.toml | no_policy | 18 | 147 | 94.44% | 0 | 0.00 | 2017288.01 | 0.000 | 97.14% | 99.39% | `{}` |
| filetypes/rtf† | max_rule | 864 | 126 | 93.87% | 1 | 793650.79 | 3709497.07 | 48.234 | 96.78% | 94.55% | `{"filegroups/documents": 0.9049994398752844, "filegroups/historical_filegroups_documents_frozen": 0.9049994398752844, "filegroups/historical_filetypes_rtf_frozen": 0.9049994398752844, "filetypes/rtf": 0.9049994398752844, "general": 0.9049994398752844}` |
| filetypes/java | joint_or_at_fp_0 | 420 | 24002 | 92.38% | 1 | 4166.32 | 19762.91 | 48.234 | 95.92% | 99.86% | `{"filegroups/java_general_layout_recovery": 0.9967110753059387, "filegroups/java_retained_hnm_recovery": 0.9959410429000854, "filegroups/source": 0.9708070158958435, "filetypes/java": 0.7719668745994568, "general": 0.7413116693496704}` |
| filetypes/gif | no_policy | 13 | 381 | 92.31% | 0 | 0.00 | 783198.33 | 0.000 | 96.00% | 99.75% | `{}` |
| filetypes/shell | learned_blend_at_fp_0 | 2233 | 26368 | 91.76% | 1 | 3792.48 | 17989.71 | 48.234 | 95.68% | 99.35% | `{}` |
| filetypes/powershell† | max_rule | 810 | 856 | 91.73% | 1 | 116822.43 | 552979.33 | 48.234 | 95.62% | 95.92% | `{"filegroups/scripts": 0.9979903273387091, "filetypes/powershell": 0.9979903273387091, "general": 0.9979903273387091}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/ne† | or_general_primary | 50 | 3 | 100.00% | 1 | 33333333.33 | 86464963.78 | 48.234 | 99.01% | 98.11% | `{"filegroups/native": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/mp3 | no_policy | 16 | 56 | 100.00% | 0 | 0.00 | 5208952.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 128 | 100.00% | 0 | 0.00 | 2313240.53 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9957609100439947, "general": 0.9994953232708265}` |
| filetypes/groovy | no_policy | 9 | 741 | 100.00% | 0 | 0.00 | 403466.24 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 2 | 60430 | 100.00% | 0 | 0.00 | 4957.24 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9957609100439947, "general": 0.9994953232708265}` |
| filetypes/pbxproj | calibrate_inherited | 1 | 8 | 100.00% | 0 | 0.00 | 31234397.81 | 0.000 | 100.00% | 100.00% | `{"filegroups/build": 0.7893214130610691, "general": 0.9994953232708265}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 6760 | 99.82% | 1 | 14792.90 | 70156.08 | 48.234 | 99.90% | 99.93% | `{"filegroups/source": 0.999130665413598, "filetypes/kotlin": 0.9871869956583398, "general": 0.9880805468955205}` |
| filetypes/elf | joint_or_at_fp_1 | 25084 | 102381 | 99.51% | 1 | 976.74 | 4633.46 | 48.234 | 99.75% | 99.90% | `{"filegroups/historical_filetypes_elf_frozen": 0.9813887476921082, "filegroups/native": 0.9047781229019165, "filetypes/elf": 0.9646856188774109, "general": 0.995267927646637}` |
| filetypes/pdf | learned_blend_at_fp_1 | 22288 | 3459 | 98.70% | 1 | 28910.09 | 137071.35 | 48.234 | 99.35% | 98.87% | `{}` |
| filetypes/batch† | specialist_primary_with_escape | 22561 | 1061 | 98.67% | 1 | 94250.71 | 446324.51 | 48.234 | 99.33% | 98.72% | `{"filegroups/scripts": 0.9970401985882249, "filetypes/batch": 0.9537565582245016, "general": 0.9963228035991045}` |
| filetypes/rar† | or_general_primary | 2892 | 10 | 98.65% | 1 | 10000000.00 | 39416330.24 | 48.234 | 99.30% | 98.62% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/cab | max_rule | 112 | 15 | 98.21% | 1 | 6666666.67 | 27939619.36 | 48.234 | 98.65% | 97.64% | `{}` |
| filetypes/ooxml† | max_rule | 8444 | 677 | 98.16% | 1 | 147710.49 | 698784.01 | 48.234 | 99.07% | 98.29% | `{"filegroups/documents": 0.9950378289200845, "filetypes/ooxml": 0.9950378289200845, "general": 0.9950378289200845}` |
| filetypes/ole_doc† | max_rule | 10987 | 3078 | 97.97% | 1 | 32488.63 | 154027.95 | 48.234 | 98.97% | 98.41% | `{"filegroups/documents": 0.9955453150194044, "filetypes/ole_doc": 0.9955453150194044, "general": 0.9955453150194044}` |
| filetypes/lnk† | max_rule | 570 | 150 | 97.72% | 1 | 666666.67 | 3123381.69 | 48.234 | 98.76% | 98.06% | `{"filegroups/config": 0.9988167742021807, "filegroups/filetypes_lnk_oct26": 0.9988167742021807, "filegroups/lnk_general_layout_recovery": 0.9988167742021807, "filegroups/lnk_recovered": 0.9988167742021807, "filetypes/lnk": 0.9988167742021807, "general": 0.9988167742021807}` |
| filetypes/7z† | max_rule | 1130 | 68 | 97.43% | 1 | 1470588.24 | 6787136.33 | 48.234 | 98.66% | 97.50% | `{"filegroups/archives": 0.9681225571929571, "filetypes/7z": 0.9681225571929571, "general": 0.9681225571929571}` |
| filetypes/vbs† | max_rule | 1757 | 565 | 97.38% | 1 | 176991.15 | 836845.37 | 48.234 | 98.65% | 97.98% | `{"filegroups/code_pooled_recovery": 0.9990844076618208, "filegroups/scripts": 0.9990844076618208, "filegroups/vbs_hnm_recovery": 0.9990844076618208, "filetypes/vbs": 0.9990844076618208, "general": 0.9990844076618208}` |
| filetypes/html | joint_or_at_fp_1 | 11736 | 59309 | 96.36% | 1 | 1686.08 | 7998.31 | 48.234 | 98.14% | 99.40% | `{"filegroups/documents": 0.9993305802345276, "filegroups/historical_filegroups_documents_frozen": 0.9527536630630493, "filegroups/historical_filetypes_html_frozen": 0.9733124375343323, "filegroups/html_benign_weight_recovery": 0.9956848621368408, "filegroups/html_general_layout_recovery": 0.9970718622207642, "filegroups/html_hnm_recovery": 0.9312760829925537, "filegroups/nightly_filetypes_html_frozen": 0.9876369833946228, "filetypes/html": 0.9960888624191284, "general": 0.9776138067245483}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1905 | 96.12% | 1 | 52493.44 | 248777.19 | 48.234 | 97.64% | 99.71% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 188 | 2079 | 95.74% | 1 | 48100.05 | 227974.76 | 48.234 | 97.56% | 99.60% | `{"filegroups/config": 0.9851402044296265, "filetypes/pkg_info": 0.9199722409248352, "general": 0.5688101053237915}` |
| filetypes/gem | joint_or_at_fp_0 | 328 | 16210 | 95.73% | 1 | 6169.03 | 29261.67 | 48.234 | 97.67% | 99.91% | `{"filegroups/archives": 0.9556777477264404, "filetypes/gem": 0.9553341269493103, "general": 0.8141842484474182}` |
| filetypes/json | joint_or_at_fp_1 | 216 | 40803 | 95.37% | 1 | 2450.80 | 11625.73 | 48.234 | 97.40% | 99.97% | `{"filegroups/config": 0.9263185858726501, "filegroups/json_general_layout_recovery": 0.9999882578849792, "filegroups/nightly_filegroups_config_frozen": 0.761475145816803, "filegroups/nightly_filetypes_json_frozen": 0.9651357531547546, "filetypes/json": 0.9466941952705383, "general": 0.850417971611023}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1170 | 25904 | 94.53% | 1 | 3860.41 | 18311.93 | 48.234 | 97.15% | 99.76% | `{}` |
| filetypes/pyproject.toml | no_policy | 18 | 147 | 94.44% | 0 | 0.00 | 2017288.01 | 0.000 | 97.14% | 99.39% | `{}` |
| filetypes/rtf† | max_rule | 864 | 126 | 93.87% | 1 | 793650.79 | 3709497.07 | 48.234 | 96.78% | 94.55% | `{"filegroups/documents": 0.9049941535394469, "filegroups/historical_filegroups_documents_frozen": 0.9049941535394469, "filegroups/historical_filetypes_rtf_frozen": 0.9049941535394469, "filetypes/rtf": 0.9049941535394469, "general": 0.9049941535394469}` |
| filetypes/java | joint_or_at_fp_0 | 420 | 24002 | 92.38% | 1 | 4166.32 | 19762.91 | 48.234 | 95.92% | 99.86% | `{"filegroups/java_general_layout_recovery": 0.9967110753059387, "filegroups/java_retained_hnm_recovery": 0.9959410429000854, "filegroups/source": 0.9708070158958435, "filetypes/java": 0.7719668745994568, "general": 0.7413116693496704}` |
| filetypes/gif | no_policy | 13 | 381 | 92.31% | 0 | 0.00 | 783198.33 | 0.000 | 96.00% | 99.75% | `{}` |
| filetypes/shell | learned_blend_at_fp_0 | 2233 | 26368 | 91.76% | 1 | 3792.48 | 17989.71 | 48.234 | 95.68% | 99.35% | `{}` |
| filetypes/powershell† | max_rule | 810 | 856 | 91.73% | 1 | 116822.43 | 552979.33 | 48.234 | 95.62% | 95.92% | `{"filegroups/scripts": 0.9979890673461193, "filetypes/powershell": 0.9979890673461193, "general": 0.9979890673461193}` |
