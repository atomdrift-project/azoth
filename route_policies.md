# Azoth Route Policy Search

Best calibrated decision policy per filetype route. `*_with_escape` policies start from the specialist/group model, then allow general/group/type escape thresholds only when they add detections inside the route FP budget.

- Calibration snapshot: `11090898893`
- Rows: 2442334 (378244 malware, 2064090 benign)

## L50 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/ne† | or_general_primary | 50 | 3 | 100.00% | 1 | 33333333.33 | 86464963.78 | 48.447 | 99.01% | 98.11% | `{"filegroups/native": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/mp3 | no_policy | 16 | 56 | 100.00% | 0 | 0.00 | 5208952.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 126 | 100.00% | 0 | 0.00 | 2349523.89 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9929005772242656, "general": 0.9994088548128063}` |
| filetypes/groovy | no_policy | 9 | 741 | 100.00% | 0 | 0.00 | 403466.24 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 2 | 60351 | 100.00% | 0 | 0.00 | 4963.73 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.9929005772242656, "general": 0.9994088548128063}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 6801 | 99.82% | 1 | 14703.72 | 69733.26 | 48.447 | 99.90% | 99.93% | `{"filegroups/source": 0.9993898292396457, "filetypes/kotlin": 0.9975287127873171, "general": 0.9689416751773957}` |
| filetypes/pdf† | max_rule | 22289 | 3456 | 98.70% | 1 | 28935.19 | 137190.27 | 48.447 | 99.35% | 98.87% | `{"filegroups/documents": 0.9915827182280273, "filetypes/pdf": 0.9915827182280273, "general": 0.9915827182280273}` |
| filetypes/batch† | max_rule | 22560 | 1059 | 98.69% | 1 | 94428.71 | 447165.94 | 48.447 | 99.34% | 98.75% | `{"filegroups/scripts": 0.99649769401802, "filetypes/batch": 0.99649769401802, "general": 0.99649769401802}` |
| filetypes/rar† | or_general_primary | 2888 | 10 | 98.68% | 1 | 10000000.00 | 39416330.24 | 48.447 | 99.32% | 98.65% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/ole_doc† | max_rule | 10986 | 3077 | 98.31% | 1 | 32499.19 | 154077.98 | 48.447 | 99.14% | 98.67% | `{"filegroups/documents": 0.99496329521114, "filetypes/ole_doc": 0.99496329521114, "general": 0.99496329521114}` |
| filetypes/cab | max_rule | 112 | 15 | 98.21% | 1 | 6666666.67 | 27939619.36 | 48.447 | 98.65% | 97.64% | `{}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8444 | 677 | 98.15% | 1 | 147710.49 | 698784.01 | 48.447 | 99.06% | 98.28% | `{"filegroups/documents": 0.980664090687524, "filetypes/ooxml": 0.9326744517567865, "general": 0.9947874812287455}` |
| filetypes/vbs† | max_rule | 1754 | 563 | 97.72% | 1 | 177619.89 | 839808.29 | 48.447 | 98.82% | 98.23% | `{"filegroups/code_pooled_recovery": 0.9990848402499155, "filegroups/scripts": 0.9990848402499155, "filegroups/vbs_hnm_recovery": 0.9990848402499155, "filetypes/vbs": 0.9990848402499155, "general": 0.9990848402499155}` |
| filetypes/lnk† | max_rule | 570 | 150 | 97.72% | 1 | 666666.67 | 3123381.69 | 48.447 | 98.76% | 98.06% | `{"filegroups/config": 0.998196224588122, "filegroups/filetypes_lnk_oct26": 0.998196224588122, "filegroups/lnk_general_layout_recovery": 0.998196224588122, "filegroups/lnk_recovered": 0.998196224588122, "filetypes/lnk": 0.998196224588122, "general": 0.998196224588122}` |
| filetypes/7z† | max_rule | 1129 | 66 | 97.52% | 1 | 1515151.52 | 6986994.62 | 48.447 | 98.70% | 97.57% | `{"filegroups/archives": 0.9686767000649875, "filetypes/7z": 0.9686767000649875, "general": 0.9686767000649875}` |
| filetypes/package.json | joint_or_at_fp_1 | 2056 | 9380 | 97.42% | 1 | 10660.98 | 50564.16 | 48.447 | 98.67% | 99.53% | `{"filegroups/config": 0.998720645904541, "filetypes/package.json": 0.8267156481742859, "general": 0.9792451858520508}` |
| filetypes/json | joint_or_at_fp_1 | 217 | 40722 | 97.24% | 1 | 2455.68 | 11648.85 | 48.447 | 98.37% | 99.98% | `{"filegroups/config": 0.9614279866218567, "filegroups/json_general_layout_recovery": 0.9999882578849792, "filegroups/nightly_filegroups_config_frozen": 0.761475145816803, "filegroups/nightly_filetypes_json_frozen": 0.9651357531547546, "filetypes/json": 0.9358801245689392, "general": 0.9011722803115845}` |
| filetypes/elf† | max_rule | 24986 | 102349 | 96.47% | 1 | 977.05 | 4634.90 | 48.447 | 98.20% | 99.31% | `{"filegroups/historical_filetypes_elf_frozen": 0.9998481079098145, "filegroups/native": 0.9998481079098145, "filetypes/elf": 0.9998481079098145, "general": 0.9998481079098145}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1909 | 96.12% | 1 | 52383.45 | 248256.43 | 48.447 | 97.64% | 99.71% | `{}` |
| filetypes/gem | joint_or_at_fp_1 | 310 | 16112 | 95.48% | 1 | 6206.55 | 29439.63 | 48.447 | 97.53% | 99.91% | `{"filegroups/archives": 0.9623122811317444, "filetypes/gem": 0.701972246170044, "general": 0.7087442874908447}` |
| filetypes/pyproject.toml | no_policy | 19 | 147 | 94.74% | 0 | 0.00 | 2017288.01 | 0.000 | 97.30% | 99.40% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 188 | 2078 | 94.68% | 1 | 48123.20 | 228084.37 | 48.447 | 97.00% | 99.51% | `{"filegroups/config": 0.9835716485977173, "filetypes/pkg_info": 0.6368818879127502, "general": 0.4795159101486206}` |
| filetypes/java | joint_or_at_fp_1 | 420 | 23998 | 94.29% | 1 | 4167.01 | 19766.21 | 48.447 | 96.94% | 99.90% | `{"filegroups/java_general_layout_recovery": 0.9967110753059387, "filegroups/java_retained_hnm_recovery": 0.9959410429000854, "filegroups/source": 0.9604671001434326, "filetypes/java": 0.8632577061653137, "general": 0.6440898776054382}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1170 | 25901 | 93.76% | 1 | 3860.85 | 18314.05 | 48.447 | 96.74% | 99.73% | `{}` |
| filetypes/rtf | joint_or_at_fp_1 | 864 | 126 | 93.75% | 1 | 793650.79 | 3709497.07 | 48.447 | 96.72% | 94.44% | `{"filegroups/documents": 0.822490930557251, "filegroups/historical_filegroups_documents_frozen": 0.9649354219436646, "filegroups/historical_filetypes_rtf_frozen": 0.7973650097846985, "filetypes/rtf": 0.8807197213172913, "general": 0.9744070768356323}` |
| filetypes/iso† | or_general_primary | 907 | 6 | 93.16% | 1 | 16666666.67 | 58180340.93 | 48.447 | 96.41% | 93.10% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/html | joint_or_at_fp_1 | 11735 | 59031 | 92.59% | 1 | 1694.03 | 8035.97 | 48.447 | 96.15% | 98.77% | `{"filegroups/documents": 0.9996914863586426, "filegroups/historical_filegroups_documents_frozen": 0.9956439137458801, "filegroups/historical_filetypes_html_frozen": 0.9977225661277771, "filegroups/html_benign_weight_recovery": 0.9965105056762695, "filegroups/html_general_layout_recovery": 0.9982547163963318, "filegroups/html_hnm_recovery": 0.9750171899795532, "filegroups/nightly_filetypes_html_frozen": 0.9963761568069458, "filetypes/html": 0.9984443783760071, "general": 0.9941657781600952}` |
| filetypes/shell | learned_blend_at_fp_1 | 2225 | 26279 | 92.31% | 1 | 3805.32 | 18050.64 | 48.447 | 95.98% | 99.40% | `{}` |
| filetypes/gif | no_policy | 13 | 350 | 92.31% | 0 | 0.00 | 852270.91 | 0.000 | 96.00% | 99.72% | `{}` |

## L100 Hostile

Levels use the [shared pool-adjusted allowance](https://github.com/atomdrift-project/collimator/blob/main/LEVELS.md): L0 allows zero observed calibration FPs; positive L allows `1 + (L - 1) * N / 100_000_000` for N benigns. Rows marked † have limited calibration resolution; the marker does not mean zero observed FPs. FP/100M is the observed rate on the reported partition. The 95% upper bound is separate from the count allowance and assumes representative sampling.

| Route | Policy | Malware | Benign | Recall | FP | FP/100M | 95% CI upper (FP/100M) | Global FP/100M | F1 | Accuracy | Thresholds |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| filetypes/ne† | or_general_primary | 50 | 3 | 100.00% | 1 | 33333333.33 | 86464963.78 | 48.447 | 99.01% | 98.11% | `{"filegroups/native": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/mp3 | no_policy | 16 | 56 | 100.00% | 0 | 0.00 | 5208952.72 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/ico | no_policy | 15 | 126 | 100.00% | 0 | 0.00 | 2349523.89 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/bmp | calibrate_inherited | 12 | 34 | 100.00% | 0 | 0.00 | 8433964.34 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.990975600888811, "general": 0.9992777604406382}` |
| filetypes/groovy | no_policy | 9 | 741 | 100.00% | 0 | 0.00 | 403466.24 | 0.000 | 100.00% | 100.00% | `{}` |
| filetypes/svg | calibrate_inherited | 2 | 60351 | 100.00% | 0 | 0.00 | 4963.73 | 0.000 | 100.00% | 100.00% | `{"filegroups/images": 0.990975600888811, "general": 0.9992777604406382}` |
| filetypes/kotlin† | specialist_primary_with_escape | 3374 | 6801 | 99.82% | 1 | 14703.72 | 69733.26 | 48.447 | 99.90% | 99.93% | `{"filegroups/source": 0.9993746130521891, "filetypes/kotlin": 0.9974661220897261, "general": 0.9687804689593341}` |
| filetypes/pdf† | max_rule | 22289 | 3456 | 98.70% | 1 | 28935.19 | 137190.27 | 48.447 | 99.35% | 98.87% | `{"filegroups/documents": 0.9915651620872051, "filetypes/pdf": 0.9915651620872051, "general": 0.9915651620872051}` |
| filetypes/batch† | max_rule | 22560 | 1059 | 98.69% | 1 | 94428.71 | 447165.94 | 48.447 | 99.34% | 98.75% | `{"filegroups/scripts": 0.9964969069905927, "filetypes/batch": 0.9964969069905927, "general": 0.9964969069905927}` |
| filetypes/rar† | or_general_primary | 2888 | 10 | 98.68% | 1 | 10000000.00 | 39416330.24 | 48.447 | 99.32% | 98.65% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/ole_doc† | max_rule | 10986 | 3077 | 98.31% | 1 | 32499.19 | 154077.98 | 48.447 | 99.14% | 98.67% | `{"filegroups/documents": 0.994952713593735, "filetypes/ole_doc": 0.994952713593735, "general": 0.994952713593735}` |
| filetypes/cab | max_rule | 112 | 15 | 98.21% | 1 | 6666666.67 | 27939619.36 | 48.447 | 98.65% | 97.64% | `{}` |
| filetypes/ooxml† | specialist_primary_with_escape | 8444 | 677 | 98.15% | 1 | 147710.49 | 698784.01 | 48.447 | 99.06% | 98.28% | `{"filegroups/documents": 0.9806622830956981, "filetypes/ooxml": 0.9326263106802002, "general": 0.9947792876264913}` |
| filetypes/vbs† | max_rule | 1754 | 563 | 97.72% | 1 | 177619.89 | 839808.29 | 48.447 | 98.82% | 98.23% | `{"filegroups/code_pooled_recovery": 0.9990840593039808, "filegroups/scripts": 0.9990840593039808, "filegroups/vbs_hnm_recovery": 0.9990840593039808, "filetypes/vbs": 0.9990840593039808, "general": 0.9990840593039808}` |
| filetypes/lnk† | max_rule | 570 | 150 | 97.72% | 1 | 666666.67 | 3123381.69 | 48.447 | 98.76% | 98.06% | `{"filegroups/config": 0.9981959003965458, "filegroups/filetypes_lnk_oct26": 0.9981959003965458, "filegroups/lnk_general_layout_recovery": 0.9981959003965458, "filegroups/lnk_recovered": 0.9981959003965458, "filetypes/lnk": 0.9981959003965458, "general": 0.9981959003965458}` |
| filetypes/7z† | max_rule | 1129 | 66 | 97.52% | 1 | 1515151.52 | 6986994.62 | 48.447 | 98.70% | 97.57% | `{"filegroups/archives": 0.9686755585214163, "filetypes/7z": 0.9686755585214163, "general": 0.9686755585214163}` |
| filetypes/package.json | joint_or_at_fp_1 | 2056 | 9380 | 97.42% | 1 | 10660.98 | 50564.16 | 48.447 | 98.67% | 99.53% | `{"filegroups/config": 0.998720645904541, "filetypes/package.json": 0.8267156481742859, "general": 0.9792451858520508}` |
| filetypes/json | joint_or_at_fp_1 | 217 | 40722 | 97.24% | 1 | 2455.68 | 11648.85 | 48.447 | 98.37% | 99.98% | `{"filegroups/config": 0.9614279866218567, "filegroups/json_general_layout_recovery": 0.9999882578849792, "filegroups/nightly_filegroups_config_frozen": 0.761475145816803, "filegroups/nightly_filetypes_json_frozen": 0.9651357531547546, "filetypes/json": 0.9358801245689392, "general": 0.9011722803115845}` |
| filetypes/elf† | max_rule | 24986 | 102349 | 96.47% | 1 | 977.05 | 4634.90 | 48.447 | 98.20% | 99.31% | `{"filegroups/historical_filetypes_elf_frozen": 0.9998392484447906, "filegroups/native": 0.9998392484447906, "filetypes/elf": 0.9998392484447906, "general": 0.9998392484447906}` |
| filetypes/static-lib | learned_blend_at_fp_1 | 129 | 1909 | 96.12% | 1 | 52383.45 | 248256.43 | 48.447 | 97.64% | 99.71% | `{}` |
| filetypes/gem | joint_or_at_fp_1 | 310 | 16112 | 95.48% | 1 | 6206.55 | 29439.63 | 48.447 | 97.53% | 99.91% | `{"filegroups/archives": 0.9623122811317444, "filetypes/gem": 0.701972246170044, "general": 0.7087442874908447}` |
| filetypes/pyproject.toml | no_policy | 19 | 147 | 94.74% | 0 | 0.00 | 2017288.01 | 0.000 | 97.30% | 99.40% | `{}` |
| filetypes/pkg_info | joint_or_at_fp_1 | 188 | 2078 | 94.68% | 1 | 48123.20 | 228084.37 | 48.447 | 97.00% | 99.51% | `{"filegroups/config": 0.9835716485977173, "filetypes/pkg_info": 0.6368818879127502, "general": 0.4795159101486206}` |
| filetypes/java | joint_or_at_fp_1 | 420 | 23998 | 94.29% | 1 | 4167.01 | 19766.21 | 48.447 | 96.94% | 99.90% | `{"filegroups/java_general_layout_recovery": 0.9967110753059387, "filegroups/java_retained_hnm_recovery": 0.9959410429000854, "filegroups/source": 0.9604671001434326, "filetypes/java": 0.8632577061653137, "general": 0.6440898776054382}` |
| filetypes/ruby | learned_blend_at_fp_1 | 1170 | 25901 | 93.76% | 1 | 3860.85 | 18314.05 | 48.447 | 96.74% | 99.73% | `{}` |
| filetypes/rtf | joint_or_at_fp_1 | 864 | 126 | 93.75% | 1 | 793650.79 | 3709497.07 | 48.447 | 96.72% | 94.44% | `{"filegroups/documents": 0.822490930557251, "filegroups/historical_filegroups_documents_frozen": 0.9649354219436646, "filegroups/historical_filetypes_rtf_frozen": 0.7973650097846985, "filetypes/rtf": 0.8807197213172913, "general": 0.9744070768356323}` |
| filetypes/iso† | or_general_primary | 907 | 6 | 93.16% | 1 | 16666666.67 | 58180340.93 | 48.447 | 96.41% | 93.10% | `{"filegroups/archives": 1.0000001192092896, "general": 1.0000001192092896}` |
| filetypes/html | joint_or_at_fp_1 | 11735 | 59031 | 92.59% | 1 | 1694.03 | 8035.97 | 48.447 | 96.15% | 98.77% | `{"filegroups/documents": 0.9996914863586426, "filegroups/historical_filegroups_documents_frozen": 0.9956439137458801, "filegroups/historical_filetypes_html_frozen": 0.9977225661277771, "filegroups/html_benign_weight_recovery": 0.9965105056762695, "filegroups/html_general_layout_recovery": 0.9982547163963318, "filegroups/html_hnm_recovery": 0.9750171899795532, "filegroups/nightly_filetypes_html_frozen": 0.9963761568069458, "filetypes/html": 0.9984443783760071, "general": 0.9941657781600952}` |
| filetypes/shell | learned_blend_at_fp_1 | 2225 | 26279 | 92.31% | 1 | 3805.32 | 18050.64 | 48.447 | 95.98% | 99.40% | `{}` |
| filetypes/gif | no_policy | 13 | 350 | 92.31% | 0 | 0.00 | 852270.91 | 0.000 | 96.00% | 99.72% | `{}` |
