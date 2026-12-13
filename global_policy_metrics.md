# Azoth Global Policy Metrics

- Rows: 7350650 (395214 malware, 6955436 benign)
- Calibration snapshot: `12032830644`
- Decision rule: `served_curve`
- Budget: one resolution-adjusted allowance per filetype; the served curve's FPR 0 uses its nominal allowance.
- Passing this empirical gate does not certify the nominal population FP rate.

| L | Severity | Nominal level | Sum of allowances | Recall | Precision | F1 | FP | Observed FP/100M | Status |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0 | hostile | 0.5 | 0 | 0.09% | 100.00% | 0.18% | 0 | 0.0 | within_adjusted_budget |
| 1 | hostile | 1.0 | 163 | 0.27% | 100.00% | 0.53% | 0 | 0.0 | within_adjusted_budget |
| 2 | hostile | 2.0 | 163 | 0.39% | 100.00% | 0.78% | 0 | 0.0 | within_adjusted_budget |
| 3 | hostile | 3.0 | 163 | 0.43% | 100.00% | 0.86% | 0 | 0.0 | within_adjusted_budget |
| 4 | hostile | 4.0 | 163 | 0.45% | 100.00% | 0.90% | 0 | 0.0 | within_adjusted_budget |
| 5 | hostile | 5.0 | 163 | 0.48% | 100.00% | 0.95% | 0 | 0.0 | within_adjusted_budget |
| 10 | hostile | 10.0 | 163 | 0.50% | 100.00% | 1.00% | 0 | 0.0 | within_adjusted_budget |
| 15 | hostile | 15.0 | 163 | 0.52% | 99.90% | 1.04% | 2 | 28.754487856692233 | exceeds_adjusted_budget |
| 20 | hostile | 20.0 | 163 | 0.53% | 99.90% | 1.05% | 2 | 28.754487856692233 | exceeds_adjusted_budget |
| 25 | hostile | 25.0 | 163 | 0.53% | 99.90% | 1.06% | 2 | 28.754487856692233 | exceeds_adjusted_budget |
| 30 | hostile | 30.0 | 163 | 0.54% | 99.91% | 1.08% | 2 | 28.754487856692233 | exceeds_adjusted_budget |
| 40 | hostile | 40.0 | 163 | 0.56% | 99.91% | 1.12% | 2 | 28.754487856692233 | exceeds_adjusted_budget |
| 50 | hostile | 50.0 | 164 | 0.63% | 99.92% | 1.24% | 2 | 28.754487856692233 | within_adjusted_budget |
| 60 | hostile | 60.0 | 164 | 5.57% | 99.99% | 10.56% | 2 | 28.754487856692233 | within_adjusted_budget |
| 70 | hostile | 70.0 | 164 | 12.44% | 100.00% | 22.12% | 2 | 28.754487856692233 | within_adjusted_budget |
| 80 | hostile | 80.0 | 164 | 15.62% | 100.00% | 27.02% | 3 | 43.13173178503835 | within_adjusted_budget |
| 90 | hostile | 90.0 | 164 | 20.48% | 100.00% | 34.00% | 3 | 43.13173178503835 | within_adjusted_budget |
| 100 | hostile | 100.0 | 165 | 26.41% | 100.00% | 41.78% | 4 | 57.508975713384466 | within_adjusted_budget |
| 125 | hostile | 125.0 | 165 | 36.34% | 100.00% | 53.31% | 7 | 100.64070749842281 | exceeds_adjusted_budget |
| 150 | hostile | 150.0 | 166 | 43.31% | 99.99% | 60.44% | 12 | 172.5269271401534 | exceeds_adjusted_budget |
| 175 | hostile | 175.0 | 166 | 48.96% | 99.99% | 65.74% | 16 | 230.03590285353786 | exceeds_adjusted_budget |
| 200 | hostile | 200.0 | 168 | 53.74% | 99.99% | 69.91% | 19 | 273.1676346385762 | exceeds_adjusted_budget |
| 250 | hostile | 250.0 | 170 | 60.52% | 99.99% | 75.40% | 22 | 316.2993664236146 | exceeds_adjusted_budget |
| 300 | hostile | 300.0 | 172 | 64.47% | 99.99% | 78.39% | 27 | 388.18558606534515 | exceeds_adjusted_budget |
| 500 | hostile | 500.0 | 182 | 72.23% | 99.99% | 83.87% | 39 | 560.7125132054986 | exceeds_adjusted_budget |
| 750 | hostile | 750.0 | 199 | 77.22% | 99.98% | 87.14% | 59 | 848.2573917724209 | exceeds_adjusted_budget |
| 1000 | hostile | 1000.0 | 214 | 80.05% | 99.98% | 88.91% | 77 | 1107.047782482651 | exceeds_adjusted_budget |
| 1250 | hostile | 1250.0 | 228 | 84.32% | 99.97% | 91.48% | 107 | 1538.3651003330344 | exceeds_adjusted_budget |
| 1500 | hostile | 1500.0 | 246 | 87.22% | 99.96% | 93.16% | 128 | 1840.287222828303 | exceeds_adjusted_budget |
| 1750 | hostile | 1750.0 | 260 | 88.34% | 99.96% | 93.79% | 144 | 2070.323125681841 | exceeds_adjusted_budget |
| 2000 | hostile | 2000.0 | 277 | 88.96% | 99.96% | 94.14% | 158 | 2271.6045406786866 | exceeds_adjusted_budget |
| 2250 | hostile | 2250.0 | 296 | 89.65% | 99.95% | 94.52% | 174 | 2501.6404435322243 | exceeds_adjusted_budget |
| 2500 | hostile | 2500.0 | 310 | 89.99% | 99.95% | 94.71% | 184 | 2645.4128828156854 | exceeds_adjusted_budget |
| 3000 | hostile | 3000.0 | 345 | 90.60% | 99.94% | 95.04% | 214 | 3076.730200666069 | exceeds_adjusted_budget |
| 4000 | hostile | 4000.0 | 410 | 90.90% | 99.94% | 95.21% | 233 | 3349.897835304645 | exceeds_adjusted_budget |
| 5000 | hostile | 5000.0 | 475 | 90.91% | 99.93% | 95.21% | 234 | 3364.275079232991 | exceeds_adjusted_budget |
| 6000 | hostile | 6000.0 | 545 | 90.91% | 99.93% | 95.21% | 234 | 3364.275079232991 | exceeds_adjusted_budget |
| 7500 | hostile | 7500.0 | 650 | 90.91% | 99.93% | 95.21% | 234 | 3364.275079232991 | exceeds_adjusted_budget |
| 10000 | hostile | 10000.0 | 820 | 90.91% | 99.93% | 95.21% | 234 | 3364.275079232991 | exceeds_adjusted_budget |
| 15000 | hostile | 15000.0 | 1165 | 90.91% | 99.25% | 94.90% | 2722 | 39134.85797295813 | exceeds_adjusted_budget |
| 20000 | hostile | 20000.0 | 1509 | 90.91% | 99.25% | 94.90% | 2722 | 39134.85797295813 | exceeds_adjusted_budget |
| 25000 | hostile | 25000.0 | 1858 | 90.91% | 99.25% | 94.90% | 2722 | 39134.85797295813 | exceeds_adjusted_budget |

At L1250, the one-sided 95% upper bound is 1806.4002348917056 FP/100M (informational).

## Routes exceeding their allowance

| L | Route | Benign | FP | Allowance | Effective gate allowance |
| ---: | --- | ---: | ---: | ---: | ---: |
| 15 | filetypes/javascript | 2190677 | 2 | 1 | 1 |
| 20 | filetypes/javascript | 2190677 | 2 | 1 | 1 |
| 25 | filetypes/javascript | 2190677 | 2 | 1 | 1 |
| 30 | filetypes/javascript | 2190677 | 2 | 1 | 1 |
| 40 | filetypes/javascript | 2190677 | 2 | 1 | 1 |
| 125 | filetypes/apk_android | 189 | 2 | 1 | 1 |
| 125 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 150 | filetypes/apk_android | 189 | 2 | 1 | 1 |
| 150 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 150 | filetypes/lua | 5261 | 2 | 1 | 1 |
| 175 | filetypes/apk_android | 189 | 2 | 1 | 1 |
| 175 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 175 | filetypes/lua | 5261 | 3 | 1 | 1 |
| 200 | filetypes/apk_android | 189 | 2 | 1 | 1 |
| 200 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 200 | filetypes/lua | 5261 | 4 | 1 | 1 |
| 250 | filetypes/apk_android | 189 | 2 | 1 | 1 |
| 250 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 250 | filetypes/lua | 5261 | 4 | 1 | 1 |
| 250 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 300 | filetypes/apk_android | 189 | 3 | 1 | 1 |
| 300 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 300 | filetypes/lua | 5261 | 4 | 1 | 1 |
| 300 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 300 | filetypes/tar | 30291 | 2 | 1 | 1 |
| 300 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 500 | filetypes/apk_android | 189 | 3 | 1 | 1 |
| 500 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 500 | filetypes/dex | 111 | 2 | 1 | 1 |
| 500 | filetypes/dmg | 106 | 2 | 1 | 1 |
| 500 | filetypes/jpeg | 6698 | 2 | 1 | 1 |
| 500 | filetypes/lua | 5261 | 6 | 1 | 1 |
| 500 | filetypes/ooxml | 1055 | 2 | 1 | 1 |
| 500 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 500 | filetypes/tar | 30291 | 2 | 1 | 1 |
| 500 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 750 | filetypes/apk_android | 189 | 4 | 1 | 1 |
| 750 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 750 | filetypes/dex | 111 | 2 | 1 | 1 |
| 750 | filetypes/dmg | 106 | 2 | 1 | 1 |
| 750 | filetypes/go_module | 33565 | 5 | 1 | 1 |
| 750 | filetypes/html | 113223 | 3 | 1 | 1 |
| 750 | filetypes/jpeg | 6698 | 2 | 1 | 1 |
| 750 | filetypes/lua | 5261 | 6 | 1 | 1 |
| 750 | filetypes/ooxml | 1055 | 3 | 1 | 1 |
| 750 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 750 | filetypes/powershell | 4360 | 2 | 1 | 1 |
| 750 | filetypes/tar | 30291 | 2 | 1 | 1 |
| 750 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 750 | filetypes/xml | 54533 | 4 | 1 | 1 |
| 1000 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 1000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 1000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 1000 | filetypes/dmg | 106 | 2 | 1 | 1 |
| 1000 | filetypes/go_module | 33565 | 5 | 1 | 1 |
| 1000 | filetypes/html | 113223 | 3 | 2 | 2 |
| 1000 | filetypes/jpeg | 6698 | 2 | 1 | 1 |
| 1000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 1000 | filetypes/ole_doc | 3510 | 4 | 1 | 1 |
| 1000 | filetypes/ooxml | 1055 | 5 | 1 | 1 |
| 1000 | filetypes/pe | 59443 | 2 | 1 | 1 |
| 1000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 1000 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 1000 | filetypes/tar | 30291 | 2 | 1 | 1 |
| 1000 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 1000 | filetypes/xml | 54533 | 7 | 1 | 1 |
| 1000 | filetypes/zip | 21886 | 2 | 1 | 1 |
| 1250 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 1250 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 1250 | filetypes/dex | 111 | 2 | 1 | 1 |
| 1250 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 1250 | filetypes/go_module | 33565 | 5 | 1 | 1 |
| 1250 | filetypes/html | 113223 | 3 | 2 | 2 |
| 1250 | filetypes/jpeg | 6698 | 2 | 1 | 1 |
| 1250 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 1250 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 1250 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 1250 | filetypes/ooxml | 1055 | 7 | 1 | 1 |
| 1250 | filetypes/pe | 59443 | 2 | 1 | 1 |
| 1250 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 1250 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 1250 | filetypes/python | 353765 | 6 | 5 | 5 |
| 1250 | filetypes/tar | 30291 | 3 | 1 | 1 |
| 1250 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 1250 | filetypes/xml | 54533 | 10 | 1 | 1 |
| 1250 | filetypes/zip | 21886 | 2 | 1 | 1 |
| 1500 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 1500 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 1500 | filetypes/dex | 111 | 2 | 1 | 1 |
| 1500 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 1500 | filetypes/go_module | 33565 | 5 | 1 | 1 |
| 1500 | filetypes/html | 113223 | 3 | 2 | 2 |
| 1500 | filetypes/iso | 4 | 2 | 1 | 1 |
| 1500 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 1500 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 1500 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 1500 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 1500 | filetypes/ooxml | 1055 | 8 | 1 | 1 |
| 1500 | filetypes/pe | 59443 | 5 | 1 | 1 |
| 1500 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 1500 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 1500 | filetypes/shell | 130746 | 4 | 2 | 2 |
| 1500 | filetypes/tar | 30291 | 8 | 1 | 1 |
| 1500 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 1500 | filetypes/xml | 54533 | 10 | 1 | 1 |
| 1500 | filetypes/zip | 21886 | 3 | 1 | 1 |
| 1750 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 1750 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 1750 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 1750 | filetypes/dex | 111 | 2 | 1 | 1 |
| 1750 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 1750 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 1750 | filetypes/go_module | 33565 | 6 | 1 | 1 |
| 1750 | filetypes/html | 113223 | 3 | 2 | 2 |
| 1750 | filetypes/iso | 4 | 2 | 1 | 1 |
| 1750 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 1750 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 1750 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 1750 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 1750 | filetypes/ooxml | 1055 | 8 | 1 | 1 |
| 1750 | filetypes/pe | 59443 | 6 | 2 | 2 |
| 1750 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 1750 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 1750 | filetypes/shell | 130746 | 4 | 3 | 3 |
| 1750 | filetypes/tar | 30291 | 9 | 1 | 1 |
| 1750 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 1750 | filetypes/xml | 54533 | 12 | 1 | 1 |
| 1750 | filetypes/zip | 21886 | 4 | 1 | 1 |
| 2000 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 2000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 2000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 2000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 2000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 2000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 2000 | filetypes/go_module | 33565 | 6 | 1 | 1 |
| 2000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 2000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 2000 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 2000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 2000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 2000 | filetypes/ooxml | 1055 | 9 | 1 | 1 |
| 2000 | filetypes/pe | 59443 | 8 | 2 | 2 |
| 2000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 2000 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 2000 | filetypes/shell | 130746 | 7 | 3 | 3 |
| 2000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 2000 | filetypes/tar | 30291 | 11 | 1 | 1 |
| 2000 | filetypes/vbs | 843 | 2 | 1 | 1 |
| 2000 | filetypes/xml | 54533 | 12 | 2 | 2 |
| 2000 | filetypes/zip | 21886 | 5 | 1 | 1 |
| 2250 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 2250 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 2250 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 2250 | filetypes/dex | 111 | 2 | 1 | 1 |
| 2250 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 2250 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 2250 | filetypes/go_module | 33565 | 6 | 1 | 1 |
| 2250 | filetypes/iso | 4 | 2 | 1 | 1 |
| 2250 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 2250 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 2250 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 2250 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 2250 | filetypes/ooxml | 1055 | 10 | 1 | 1 |
| 2250 | filetypes/pe | 59443 | 8 | 2 | 2 |
| 2250 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 2250 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 2250 | filetypes/shell | 130746 | 9 | 3 | 3 |
| 2250 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 2250 | filetypes/tar | 30291 | 14 | 1 | 1 |
| 2250 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 2250 | filetypes/xml | 54533 | 14 | 2 | 2 |
| 2250 | filetypes/zip | 21886 | 6 | 1 | 1 |
| 2500 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 2500 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 2500 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 2500 | filetypes/dex | 111 | 2 | 1 | 1 |
| 2500 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 2500 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 2500 | filetypes/go_module | 33565 | 6 | 1 | 1 |
| 2500 | filetypes/iso | 4 | 2 | 1 | 1 |
| 2500 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 2500 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 2500 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 2500 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 2500 | filetypes/ooxml | 1055 | 11 | 1 | 1 |
| 2500 | filetypes/pe | 59443 | 8 | 2 | 2 |
| 2500 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 2500 | filetypes/powershell | 4360 | 3 | 1 | 1 |
| 2500 | filetypes/python_bytecode | 149573 | 5 | 4 | 4 |
| 2500 | filetypes/shell | 130746 | 9 | 4 | 4 |
| 2500 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 2500 | filetypes/tar | 30291 | 15 | 1 | 1 |
| 2500 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 2500 | filetypes/xml | 54533 | 14 | 2 | 2 |
| 2500 | filetypes/zip | 21886 | 9 | 1 | 1 |
| 3000 | filetypes/apk_android | 189 | 5 | 1 | 1 |
| 3000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 3000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 3000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 3000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 3000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 3000 | filetypes/go_module | 33565 | 7 | 2 | 2 |
| 3000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 3000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 3000 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 3000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 3000 | filetypes/macho | 13547 | 2 | 1 | 1 |
| 3000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 3000 | filetypes/ooxml | 1055 | 11 | 1 | 1 |
| 3000 | filetypes/pe | 59443 | 8 | 2 | 2 |
| 3000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 3000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 3000 | filetypes/python_bytecode | 149573 | 8 | 5 | 5 |
| 3000 | filetypes/shell | 130746 | 9 | 4 | 4 |
| 3000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 3000 | filetypes/tar | 30291 | 18 | 1 | 1 |
| 3000 | filetypes/unknown | 54403 | 5 | 2 | 2 |
| 3000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 3000 | filetypes/xml | 54533 | 17 | 2 | 2 |
| 3000 | filetypes/zip | 21886 | 10 | 1 | 1 |
| 4000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 4000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 4000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 4000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 4000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 4000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 4000 | filetypes/go_module | 33565 | 7 | 2 | 2 |
| 4000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 4000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 4000 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 4000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 4000 | filetypes/macho | 13547 | 2 | 1 | 1 |
| 4000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 4000 | filetypes/ooxml | 1055 | 14 | 1 | 1 |
| 4000 | filetypes/pe | 59443 | 9 | 3 | 3 |
| 4000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 4000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 4000 | filetypes/python_bytecode | 149573 | 8 | 6 | 6 |
| 4000 | filetypes/shell | 130746 | 10 | 6 | 6 |
| 4000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 4000 | filetypes/tar | 30291 | 19 | 2 | 2 |
| 4000 | filetypes/unknown | 54403 | 6 | 3 | 3 |
| 4000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 4000 | filetypes/xml | 54533 | 17 | 3 | 3 |
| 4000 | filetypes/zip | 21886 | 12 | 1 | 1 |
| 5000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 5000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 5000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 5000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 5000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 5000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 5000 | filetypes/go_module | 33565 | 7 | 2 | 2 |
| 5000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 5000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 5000 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 5000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 5000 | filetypes/macho | 13547 | 2 | 1 | 1 |
| 5000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 5000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 5000 | filetypes/pe | 59443 | 9 | 3 | 3 |
| 5000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 5000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 5000 | filetypes/shell | 130746 | 10 | 7 | 7 |
| 5000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 5000 | filetypes/tar | 30291 | 19 | 2 | 2 |
| 5000 | filetypes/unknown | 54403 | 6 | 3 | 3 |
| 5000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 5000 | filetypes/xml | 54533 | 17 | 3 | 3 |
| 5000 | filetypes/zip | 21886 | 12 | 2 | 2 |
| 6000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 6000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 6000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 6000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 6000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 6000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 6000 | filetypes/go_module | 33565 | 7 | 3 | 3 |
| 6000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 6000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 6000 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 6000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 6000 | filetypes/macho | 13547 | 2 | 1 | 1 |
| 6000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 6000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 6000 | filetypes/pe | 59443 | 9 | 4 | 4 |
| 6000 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 6000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 6000 | filetypes/shell | 130746 | 10 | 8 | 8 |
| 6000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 6000 | filetypes/tar | 30291 | 19 | 2 | 2 |
| 6000 | filetypes/unknown | 54403 | 6 | 4 | 4 |
| 6000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 6000 | filetypes/xml | 54533 | 17 | 4 | 4 |
| 6000 | filetypes/zip | 21886 | 12 | 2 | 2 |
| 7500 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 7500 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 7500 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 7500 | filetypes/dex | 111 | 2 | 1 | 1 |
| 7500 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 7500 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 7500 | filetypes/go_module | 33565 | 7 | 3 | 3 |
| 7500 | filetypes/iso | 4 | 2 | 1 | 1 |
| 7500 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 7500 | filetypes/kotlin | 12489 | 2 | 1 | 1 |
| 7500 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 7500 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 7500 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 7500 | filetypes/pe | 59443 | 9 | 5 | 5 |
| 7500 | filetypes/plist | 13155 | 2 | 1 | 1 |
| 7500 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 7500 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 7500 | filetypes/tar | 30291 | 19 | 3 | 3 |
| 7500 | filetypes/unknown | 54403 | 6 | 5 | 5 |
| 7500 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 7500 | filetypes/xml | 54533 | 17 | 5 | 5 |
| 7500 | filetypes/zip | 21886 | 12 | 2 | 2 |
| 10000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 10000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 10000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 10000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 10000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 10000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 10000 | filetypes/go_module | 33565 | 7 | 4 | 4 |
| 10000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 10000 | filetypes/jpeg | 6698 | 3 | 1 | 1 |
| 10000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 10000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 10000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 10000 | filetypes/pe | 59443 | 9 | 6 | 6 |
| 10000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 10000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 10000 | filetypes/tar | 30291 | 19 | 4 | 4 |
| 10000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 10000 | filetypes/xml | 54533 | 17 | 6 | 6 |
| 10000 | filetypes/zip | 21886 | 12 | 3 | 3 |
| 15000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 15000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 15000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 15000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 15000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 15000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 15000 | filetypes/go_module | 33565 | 7 | 6 | 6 |
| 15000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 15000 | filetypes/jpeg | 6698 | 3 | 2 | 2 |
| 15000 | filetypes/lua | 5261 | 7 | 1 | 1 |
| 15000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 15000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 15000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 15000 | filetypes/pyproject.toml | 1492 | 2 | 1 | 1 |
| 15000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 15000 | filetypes/swift | 7038 | 2487 | 2 | 2 |
| 15000 | filetypes/tar | 30291 | 19 | 5 | 5 |
| 15000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 15000 | filetypes/xml | 54533 | 17 | 9 | 9 |
| 15000 | filetypes/zip | 21886 | 12 | 4 | 4 |
| 20000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 20000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 20000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 20000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 20000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 20000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 20000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 20000 | filetypes/jpeg | 6698 | 3 | 2 | 2 |
| 20000 | filetypes/lua | 5261 | 7 | 2 | 2 |
| 20000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 20000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 20000 | filetypes/powershell | 4360 | 4 | 1 | 1 |
| 20000 | filetypes/pyproject.toml | 1492 | 2 | 1 | 1 |
| 20000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 20000 | filetypes/swift | 7038 | 2487 | 2 | 2 |
| 20000 | filetypes/tar | 30291 | 19 | 7 | 7 |
| 20000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 20000 | filetypes/xml | 54533 | 17 | 11 | 11 |
| 20000 | filetypes/zip | 21886 | 12 | 5 | 5 |
| 25000 | filetypes/apk_android | 189 | 8 | 1 | 1 |
| 25000 | filetypes/crx | 2366 | 2 | 1 | 1 |
| 25000 | filetypes/deb | 2998 | 2 | 1 | 1 |
| 25000 | filetypes/dex | 111 | 2 | 1 | 1 |
| 25000 | filetypes/dmg | 106 | 5 | 1 | 1 |
| 25000 | filetypes/dos_com | 53 | 2 | 1 | 1 |
| 25000 | filetypes/iso | 4 | 2 | 1 | 1 |
| 25000 | filetypes/jpeg | 6698 | 3 | 2 | 2 |
| 25000 | filetypes/lua | 5261 | 7 | 2 | 2 |
| 25000 | filetypes/ole_doc | 3510 | 5 | 1 | 1 |
| 25000 | filetypes/ooxml | 1055 | 15 | 1 | 1 |
| 25000 | filetypes/powershell | 4360 | 4 | 2 | 2 |
| 25000 | filetypes/pyproject.toml | 1492 | 2 | 1 | 1 |
| 25000 | filetypes/static-lib | 2326 | 2 | 1 | 1 |
| 25000 | filetypes/swift | 7038 | 2487 | 2 | 2 |
| 25000 | filetypes/tar | 30291 | 19 | 8 | 8 |
| 25000 | filetypes/vbs | 843 | 3 | 1 | 1 |
| 25000 | filetypes/xml | 54533 | 17 | 14 | 14 |
| 25000 | filetypes/zip | 21886 | 12 | 6 | 6 |
