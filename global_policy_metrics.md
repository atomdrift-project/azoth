# Azoth Global Policy Metrics

- Rows: 2555289 (385865 malware, 2169424 benign)
- Calibration snapshot: `11789948121`
- Decision rule: `served_curve`
- Budget: one resolution-adjusted allowance per filetype; the served curve's FPR 0 uses its nominal allowance.
- Passing this empirical gate does not certify the nominal population FP rate.

| L | Severity | Nominal level | Sum of allowances | Recall | Precision | F1 | FP | Observed FP/100M | Status |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0 | hostile | 0.5 | 0 | 0.00% | 100.00% | 0.00% | 0 | 0.0 | within_adjusted_budget |
| 1 | hostile | 1.0 | 157 | 0.00% | 100.00% | 0.00% | 0 | 0.0 | within_adjusted_budget |
| 2 | hostile | 2.0 | 157 | 0.00% | 50.00% | 0.00% | 1 | 46.09518471262418 | within_adjusted_budget |
| 3 | hostile | 3.0 | 157 | 0.00% | 50.00% | 0.00% | 1 | 46.09518471262418 | within_adjusted_budget |
| 4 | hostile | 4.0 | 157 | 0.00% | 50.00% | 0.00% | 1 | 46.09518471262418 | within_adjusted_budget |
| 5 | hostile | 5.0 | 157 | 0.00% | 66.67% | 0.00% | 1 | 46.09518471262418 | within_adjusted_budget |
| 10 | hostile | 10.0 | 157 | 0.00% | 90.00% | 0.00% | 1 | 46.09518471262418 | within_adjusted_budget |
| 15 | hostile | 15.0 | 157 | 0.01% | 96.43% | 0.01% | 1 | 46.09518471262418 | within_adjusted_budget |
| 20 | hostile | 20.0 | 157 | 0.01% | 97.62% | 0.02% | 1 | 46.09518471262418 | within_adjusted_budget |
| 25 | hostile | 25.0 | 157 | 0.02% | 98.51% | 0.03% | 1 | 46.09518471262418 | within_adjusted_budget |
| 30 | hostile | 30.0 | 157 | 0.03% | 99.09% | 0.06% | 1 | 46.09518471262418 | within_adjusted_budget |
| 40 | hostile | 40.0 | 157 | 0.05% | 99.45% | 0.09% | 1 | 46.09518471262418 | within_adjusted_budget |
| 50 | hostile | 50.0 | 157 | 0.30% | 99.91% | 0.60% | 1 | 46.09518471262418 | within_adjusted_budget |
| 60 | hostile | 60.0 | 157 | 1.21% | 99.98% | 2.39% | 1 | 46.09518471262418 | within_adjusted_budget |
| 70 | hostile | 70.0 | 157 | 2.61% | 99.99% | 5.09% | 1 | 46.09518471262418 | within_adjusted_budget |
| 80 | hostile | 80.0 | 157 | 3.45% | 99.98% | 6.67% | 2 | 92.19036942524836 | within_adjusted_budget |
| 90 | hostile | 90.0 | 157 | 4.07% | 99.99% | 7.82% | 2 | 92.19036942524836 | within_adjusted_budget |
| 100 | hostile | 100.0 | 157 | 5.26% | 99.99% | 10.00% | 2 | 92.19036942524836 | within_adjusted_budget |
| 125 | hostile | 125.0 | 157 | 10.22% | 99.99% | 18.54% | 2 | 92.19036942524836 | within_adjusted_budget |
| 150 | hostile | 150.0 | 157 | 11.61% | 100.00% | 20.81% | 2 | 92.19036942524836 | within_adjusted_budget |
| 175 | hostile | 175.0 | 157 | 12.27% | 100.00% | 21.86% | 2 | 92.19036942524836 | within_adjusted_budget |
| 200 | hostile | 200.0 | 157 | 12.82% | 100.00% | 22.72% | 2 | 92.19036942524836 | within_adjusted_budget |
| 250 | hostile | 250.0 | 157 | 16.38% | 100.00% | 28.15% | 3 | 138.28555413787254 | exceeds_adjusted_budget |
| 300 | hostile | 300.0 | 157 | 17.76% | 99.99% | 30.17% | 5 | 230.47592356312092 | exceeds_adjusted_budget |
| 500 | hostile | 500.0 | 159 | 24.63% | 99.99% | 39.52% | 6 | 276.5711082757451 | exceeds_adjusted_budget |
| 750 | hostile | 750.0 | 160 | 35.22% | 99.99% | 52.09% | 8 | 368.76147770099345 | exceeds_adjusted_budget |
| 1000 | hostile | 1000.0 | 165 | 42.42% | 99.99% | 59.57% | 10 | 460.95184712624183 | exceeds_adjusted_budget |
| 1250 | hostile | 1250.0 | 167 | 49.32% | 99.99% | 66.06% | 14 | 645.3325859767385 | exceeds_adjusted_budget |
| 1500 | hostile | 1500.0 | 171 | 54.99% | 99.99% | 70.96% | 14 | 645.3325859767385 | exceeds_adjusted_budget |
| 1750 | hostile | 1750.0 | 177 | 59.99% | 99.99% | 74.99% | 20 | 921.9036942524837 | exceeds_adjusted_budget |
| 2000 | hostile | 2000.0 | 181 | 64.07% | 99.99% | 78.10% | 28 | 1290.665171953477 | exceeds_adjusted_budget |
| 2250 | hostile | 2250.0 | 185 | 67.68% | 99.98% | 80.72% | 41 | 1889.9025732175915 | exceeds_adjusted_budget |
| 2500 | hostile | 2500.0 | 190 | 68.22% | 99.98% | 81.10% | 42 | 1935.9977579302156 | exceeds_adjusted_budget |
| 3000 | hostile | 3000.0 | 201 | 70.41% | 99.98% | 82.63% | 48 | 2212.5688662059606 | exceeds_adjusted_budget |
| 4000 | hostile | 4000.0 | 222 | 73.15% | 99.98% | 84.48% | 64 | 2950.0918216079476 | exceeds_adjusted_budget |
| 5000 | hostile | 5000.0 | 241 | 75.68% | 99.97% | 86.15% | 74 | 3411.0436687341894 | exceeds_adjusted_budget |
| 6000 | hostile | 6000.0 | 261 | 79.89% | 99.97% | 88.81% | 100 | 4609.518471262418 | exceeds_adjusted_budget |
| 7500 | hostile | 7500.0 | 292 | 81.85% | 99.96% | 90.00% | 124 | 5715.802904365399 | exceeds_adjusted_budget |
| 10000 | hostile | 10000.0 | 344 | 84.48% | 99.85% | 91.52% | 482 | 22217.879031484856 | exceeds_adjusted_budget |
| 15000 | hostile | 15000.0 | 450 | 88.04% | 99.81% | 93.56% | 642 | 29593.108585504724 | exceeds_adjusted_budget |
| 20000 | hostile | 20000.0 | 557 | 89.72% | 99.76% | 94.47% | 828 | 38166.81294205282 | exceeds_adjusted_budget |
| 25000 | hostile | 25000.0 | 663 | 90.68% | 99.71% | 94.98% | 1028 | 47385.849884577656 | exceeds_adjusted_budget |

At L6000, the one-sided 95% upper bound is 5442.863209815568 FP/100M (informational).

## Routes exceeding their allowance

| L | Route | Benign | FP | Allowance | Effective gate allowance |
| ---: | --- | ---: | ---: | ---: | ---: |
| 250 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 300 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 500 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 500 | filetypes/python_bytecode | 128259 | 2 | 1 | 1 |
| 750 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 750 | filetypes/python_bytecode | 128259 | 2 | 1 | 1 |
| 750 | filetypes/text | 75265 | 2 | 1 | 1 |
| 1000 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 1000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 1000 | filetypes/text | 75265 | 2 | 1 | 1 |
| 1250 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 1250 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 1250 | filetypes/powershell | 906 | 2 | 1 | 1 |
| 1250 | filetypes/text | 75265 | 2 | 1 | 1 |
| 1500 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 1500 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 1500 | filetypes/powershell | 906 | 2 | 1 | 1 |
| 1750 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 1750 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 1750 | filetypes/powershell | 906 | 2 | 1 | 1 |
| 2000 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 2000 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 2000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 2000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 2000 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 2000 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 2000 | filetypes/powershell | 906 | 2 | 1 | 1 |
| 2000 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 2250 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 2250 | filetypes/data | 26164 | 2 | 1 | 1 |
| 2250 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 2250 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 2250 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 2250 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 2250 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 2250 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 2250 | filetypes/vbs | 585 | 2 | 1 | 1 |
| 2250 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 2500 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 2500 | filetypes/data | 26164 | 2 | 1 | 1 |
| 2500 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 2500 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 2500 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 2500 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 2500 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 2500 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 2500 | filetypes/vbs | 585 | 2 | 1 | 1 |
| 2500 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 3000 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 3000 | filetypes/data | 26164 | 2 | 1 | 1 |
| 3000 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 3000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 3000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 3000 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 3000 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 3000 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 3000 | filetypes/vbs | 585 | 2 | 1 | 1 |
| 3000 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 4000 | filetypes/apk_android | 69 | 2 | 1 | 1 |
| 4000 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 4000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 4000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 4000 | filetypes/javascript | 234558 | 13 | 10 | 10 |
| 4000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 4000 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 4000 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 4000 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 4000 | filetypes/vbs | 585 | 2 | 1 | 1 |
| 4000 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 5000 | filetypes/7z | 62 | 2 | 1 | 1 |
| 5000 | filetypes/apk_android | 69 | 3 | 1 | 1 |
| 5000 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 5000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 5000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 5000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 5000 | filetypes/jar | 4469 | 2 | 1 | 1 |
| 5000 | filetypes/javascript | 234558 | 14 | 12 | 12 |
| 5000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 5000 | filetypes/macho | 4520 | 3 | 1 | 1 |
| 5000 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 5000 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 5000 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 5000 | filetypes/vbs | 585 | 2 | 1 | 1 |
| 5000 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 6000 | filetypes/7z | 62 | 6 | 1 | 1 |
| 6000 | filetypes/apk_android | 69 | 3 | 1 | 1 |
| 6000 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 6000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 6000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 6000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 6000 | filetypes/jar | 4469 | 4 | 1 | 1 |
| 6000 | filetypes/jpeg | 5110 | 5 | 1 | 1 |
| 6000 | filetypes/kotlin | 6868 | 2 | 1 | 1 |
| 6000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 6000 | filetypes/macho | 4520 | 4 | 1 | 1 |
| 6000 | filetypes/msi | 132 | 2 | 1 | 1 |
| 6000 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 6000 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 6000 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 6000 | filetypes/vbs | 585 | 4 | 1 | 1 |
| 6000 | filetypes/whl | 14336 | 2 | 1 | 1 |
| 7500 | filetypes/7z | 62 | 6 | 1 | 1 |
| 7500 | filetypes/apk_android | 69 | 3 | 1 | 1 |
| 7500 | filetypes/crx | 2360 | 2 | 1 | 1 |
| 7500 | filetypes/dmg | 104 | 2 | 1 | 1 |
| 7500 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 7500 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 7500 | filetypes/iso | 2 | 2 | 1 | 1 |
| 7500 | filetypes/jar | 4469 | 5 | 1 | 1 |
| 7500 | filetypes/jpeg | 5110 | 7 | 1 | 1 |
| 7500 | filetypes/kotlin | 6868 | 4 | 1 | 1 |
| 7500 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 7500 | filetypes/macho | 4520 | 8 | 1 | 1 |
| 7500 | filetypes/msi | 132 | 3 | 1 | 1 |
| 7500 | filetypes/ole_doc | 3273 | 2 | 1 | 1 |
| 7500 | filetypes/plist | 12676 | 2 | 1 | 1 |
| 7500 | filetypes/powershell | 906 | 3 | 1 | 1 |
| 7500 | filetypes/rust | 46345 | 5 | 4 | 4 |
| 7500 | filetypes/vbs | 585 | 4 | 1 | 1 |
| 10000 | filetypes/7z | 62 | 7 | 1 | 1 |
| 10000 | filetypes/aiff | 4 | 4 | 1 | 1 |
| 10000 | filetypes/apk_android | 69 | 3 | 1 | 1 |
| 10000 | filetypes/crx | 2360 | 5 | 1 | 1 |
| 10000 | filetypes/dmg | 104 | 3 | 1 | 1 |
| 10000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 10000 | filetypes/groovy | 797 | 2 | 1 | 1 |
| 10000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 10000 | filetypes/jar | 4469 | 5 | 1 | 1 |
| 10000 | filetypes/jpeg | 5110 | 8 | 1 | 1 |
| 10000 | filetypes/kotlin | 6868 | 7 | 1 | 1 |
| 10000 | filetypes/lnk | 154 | 3 | 1 | 1 |
| 10000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 10000 | filetypes/macho | 4520 | 10 | 1 | 1 |
| 10000 | filetypes/mp3 | 81 | 81 | 1 | 1 |
| 10000 | filetypes/msi | 132 | 3 | 1 | 1 |
| 10000 | filetypes/ole_doc | 3273 | 3 | 1 | 1 |
| 10000 | filetypes/package.json | 9385 | 2 | 1 | 1 |
| 10000 | filetypes/pdf | 3534 | 3 | 1 | 1 |
| 10000 | filetypes/plist | 12676 | 4 | 2 | 2 |
| 10000 | filetypes/powershell | 906 | 4 | 1 | 1 |
| 10000 | filetypes/python_sdist | 2765 | 2 | 1 | 1 |
| 10000 | filetypes/rtf | 108 | 108 | 1 | 1 |
| 10000 | filetypes/rust | 46345 | 18 | 5 | 5 |
| 10000 | filetypes/tar | 23662 | 4 | 3 | 3 |
| 10000 | filetypes/vbs | 585 | 4 | 1 | 1 |
| 10000 | filetypes/wav | 88 | 88 | 1 | 1 |
| 10000 | filetypes/whl | 14336 | 3 | 2 | 2 |
| 10000 | filetypes/xml | 43943 | 12 | 5 | 5 |
| 10000 | filetypes/zip | 18502 | 4 | 2 | 2 |
| 15000 | filetypes/7z | 62 | 8 | 1 | 1 |
| 15000 | filetypes/aiff | 4 | 4 | 1 | 1 |
| 15000 | filetypes/apk_android | 69 | 5 | 1 | 1 |
| 15000 | filetypes/crx | 2360 | 12 | 1 | 1 |
| 15000 | filetypes/csharp | 10877 | 6 | 2 | 2 |
| 15000 | filetypes/dmg | 104 | 6 | 1 | 1 |
| 15000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 15000 | filetypes/gif | 436 | 2 | 1 | 1 |
| 15000 | filetypes/groovy | 797 | 3 | 1 | 1 |
| 15000 | filetypes/gz | 36551 | 7 | 6 | 6 |
| 15000 | filetypes/ico | 129 | 3 | 1 | 1 |
| 15000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 15000 | filetypes/jar | 4469 | 8 | 1 | 1 |
| 15000 | filetypes/java | 23730 | 8 | 4 | 4 |
| 15000 | filetypes/jpeg | 5110 | 12 | 1 | 1 |
| 15000 | filetypes/json | 41384 | 12 | 7 | 7 |
| 15000 | filetypes/kotlin | 6868 | 9 | 2 | 2 |
| 15000 | filetypes/lnk | 154 | 9 | 1 | 1 |
| 15000 | filetypes/lua | 3208 | 3 | 1 | 1 |
| 15000 | filetypes/macho | 4520 | 13 | 1 | 1 |
| 15000 | filetypes/mp3 | 81 | 81 | 1 | 1 |
| 15000 | filetypes/msi | 132 | 4 | 1 | 1 |
| 15000 | filetypes/ole_doc | 3273 | 5 | 1 | 1 |
| 15000 | filetypes/pdf | 3534 | 6 | 1 | 1 |
| 15000 | filetypes/pe | 33017 | 9 | 5 | 5 |
| 15000 | filetypes/pkg_info | 2179 | 2 | 1 | 1 |
| 15000 | filetypes/plist | 12676 | 5 | 2 | 2 |
| 15000 | filetypes/powershell | 906 | 6 | 1 | 1 |
| 15000 | filetypes/python_sdist | 2765 | 2 | 1 | 1 |
| 15000 | filetypes/rar | 3 | 2 | 1 | 1 |
| 15000 | filetypes/rtf | 108 | 108 | 1 | 1 |
| 15000 | filetypes/ruby | 25883 | 6 | 4 | 4 |
| 15000 | filetypes/rust | 46345 | 38 | 7 | 7 |
| 15000 | filetypes/static-lib | 1900 | 2 | 1 | 1 |
| 15000 | filetypes/tar | 23662 | 6 | 4 | 4 |
| 15000 | filetypes/text | 75265 | 15 | 12 | 12 |
| 15000 | filetypes/vbs | 585 | 5 | 1 | 1 |
| 15000 | filetypes/wav | 88 | 88 | 1 | 1 |
| 15000 | filetypes/xml | 43943 | 27 | 7 | 7 |
| 15000 | filetypes/zip | 18502 | 6 | 3 | 3 |
| 20000 | filetypes/7z | 62 | 12 | 1 | 1 |
| 20000 | filetypes/aiff | 4 | 4 | 1 | 1 |
| 20000 | filetypes/apk_android | 69 | 9 | 1 | 1 |
| 20000 | filetypes/crx | 2360 | 18 | 1 | 1 |
| 20000 | filetypes/csharp | 10877 | 14 | 3 | 3 |
| 20000 | filetypes/dmg | 104 | 10 | 1 | 1 |
| 20000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 20000 | filetypes/gif | 436 | 4 | 1 | 1 |
| 20000 | filetypes/go_module | 16966 | 12 | 4 | 4 |
| 20000 | filetypes/groovy | 797 | 3 | 1 | 1 |
| 20000 | filetypes/ico | 129 | 3 | 1 | 1 |
| 20000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 20000 | filetypes/jar | 4469 | 9 | 1 | 1 |
| 20000 | filetypes/java | 23730 | 10 | 5 | 5 |
| 20000 | filetypes/jpeg | 5110 | 18 | 2 | 2 |
| 20000 | filetypes/json | 41384 | 15 | 9 | 9 |
| 20000 | filetypes/kotlin | 6868 | 12 | 2 | 2 |
| 20000 | filetypes/lnk | 154 | 47 | 1 | 1 |
| 20000 | filetypes/lua | 3208 | 4 | 1 | 1 |
| 20000 | filetypes/macho | 4520 | 13 | 1 | 1 |
| 20000 | filetypes/mp3 | 81 | 81 | 1 | 1 |
| 20000 | filetypes/msi | 132 | 4 | 1 | 1 |
| 20000 | filetypes/ole_doc | 3273 | 6 | 1 | 1 |
| 20000 | filetypes/ooxml | 712 | 2 | 1 | 1 |
| 20000 | filetypes/pdf | 3534 | 8 | 1 | 1 |
| 20000 | filetypes/pe | 33017 | 14 | 7 | 7 |
| 20000 | filetypes/pkg_info | 2179 | 6 | 1 | 1 |
| 20000 | filetypes/plist | 12676 | 5 | 3 | 3 |
| 20000 | filetypes/powershell | 906 | 8 | 1 | 1 |
| 20000 | filetypes/pyproject.toml | 119 | 3 | 1 | 1 |
| 20000 | filetypes/python_sdist | 2765 | 4 | 1 | 1 |
| 20000 | filetypes/rar | 3 | 2 | 1 | 1 |
| 20000 | filetypes/rtf | 108 | 108 | 1 | 1 |
| 20000 | filetypes/ruby | 25883 | 13 | 6 | 6 |
| 20000 | filetypes/rust | 46345 | 46 | 10 | 10 |
| 20000 | filetypes/static-lib | 1900 | 7 | 1 | 1 |
| 20000 | filetypes/tar | 23662 | 8 | 5 | 5 |
| 20000 | filetypes/text | 75265 | 25 | 16 | 16 |
| 20000 | filetypes/vbs | 585 | 8 | 1 | 1 |
| 20000 | filetypes/wav | 88 | 88 | 1 | 1 |
| 20000 | filetypes/whl | 14336 | 4 | 3 | 3 |
| 20000 | filetypes/xml | 43943 | 34 | 9 | 9 |
| 20000 | filetypes/zip | 18502 | 7 | 4 | 4 |
| 25000 | filetypes/7z | 62 | 12 | 1 | 1 |
| 25000 | filetypes/aiff | 4 | 4 | 1 | 1 |
| 25000 | filetypes/apk_android | 69 | 12 | 1 | 1 |
| 25000 | filetypes/crx | 2360 | 23 | 1 | 1 |
| 25000 | filetypes/csharp | 10877 | 16 | 3 | 3 |
| 25000 | filetypes/deb | 2972 | 2 | 1 | 1 |
| 25000 | filetypes/dmg | 104 | 11 | 1 | 1 |
| 25000 | filetypes/dos_com | 33 | 2 | 1 | 1 |
| 25000 | filetypes/gif | 436 | 4 | 1 | 1 |
| 25000 | filetypes/go_module | 16966 | 12 | 5 | 5 |
| 25000 | filetypes/groovy | 797 | 3 | 1 | 1 |
| 25000 | filetypes/ico | 129 | 3 | 1 | 1 |
| 25000 | filetypes/iso | 2 | 2 | 1 | 1 |
| 25000 | filetypes/jar | 4469 | 9 | 2 | 2 |
| 25000 | filetypes/java | 23730 | 14 | 6 | 6 |
| 25000 | filetypes/jpeg | 5110 | 21 | 2 | 2 |
| 25000 | filetypes/json | 41384 | 24 | 11 | 11 |
| 25000 | filetypes/kotlin | 6868 | 14 | 2 | 2 |
| 25000 | filetypes/lnk | 154 | 154 | 1 | 1 |
| 25000 | filetypes/lua | 3208 | 4 | 1 | 1 |
| 25000 | filetypes/macho | 4520 | 14 | 2 | 2 |
| 25000 | filetypes/mp3 | 81 | 81 | 1 | 1 |
| 25000 | filetypes/msi | 132 | 6 | 1 | 1 |
| 25000 | filetypes/ole_doc | 3273 | 10 | 1 | 1 |
| 25000 | filetypes/ooxml | 712 | 4 | 1 | 1 |
| 25000 | filetypes/pdf | 3534 | 10 | 1 | 1 |
| 25000 | filetypes/pe | 33017 | 18 | 9 | 9 |
| 25000 | filetypes/pkg_info | 2179 | 10 | 1 | 1 |
| 25000 | filetypes/plist | 12676 | 5 | 4 | 4 |
| 25000 | filetypes/powershell | 906 | 9 | 1 | 1 |
| 25000 | filetypes/pyproject.toml | 119 | 8 | 1 | 1 |
| 25000 | filetypes/python_sdist | 2765 | 4 | 1 | 1 |
| 25000 | filetypes/rar | 3 | 2 | 1 | 1 |
| 25000 | filetypes/rtf | 108 | 108 | 1 | 1 |
| 25000 | filetypes/ruby | 25883 | 18 | 7 | 7 |
| 25000 | filetypes/rust | 46345 | 51 | 12 | 12 |
| 25000 | filetypes/static-lib | 1900 | 9 | 1 | 1 |
| 25000 | filetypes/tar | 23662 | 8 | 6 | 6 |
| 25000 | filetypes/text | 75265 | 27 | 19 | 19 |
| 25000 | filetypes/vbs | 585 | 13 | 1 | 1 |
| 25000 | filetypes/wav | 88 | 88 | 1 | 1 |
| 25000 | filetypes/xml | 43943 | 40 | 11 | 11 |
| 25000 | filetypes/zip | 18502 | 7 | 5 | 5 |
