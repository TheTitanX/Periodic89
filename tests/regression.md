# Hardware regression checklist

Target: original TI-89, AMS 2.09. Run from Home or the native menu. Approximate results are subject to displayed precision. Scientific database review and subsequent hardware confirmation are complete.

| Command | Expected |
| --- | --- |
| `periodic\lookup("Tung")` | Tungsten |
| `periodic\lookup(118)` | Oganesson |
| `periodic\lookup("ium")` | Multiple matches |
| `periodic\mass("Ca(OH)2")` | 74.092 g/mol |
| `periodic\mass("Co")` | 58.933 g/mol |
| `periodic\mass("CO")` | 28.010 g/mol |
| `periodic\mass("CuSO4.5H2O")` | About 249.68 g/mol |
| `periodic\mass("H0O")` | Invalid formula |
| `periodic\mass("Og")` | No standard atomic weight |
| `periodic\percent("H2O")` | H ~11.19%, O ~88.81% |
| `periodic\balance("H2+O2=H2O")` | 2H2+O2=2H2O |
| `periodic\grams({"H2O",2})` | 36.03 g |
| `periodic\moles({"H2O",18.015})` | 1 mol |
| `periodic\gas({1,0,1,273.15})` | About 22.414 L |
| `periodic\molar({0.5,2})` | 0.25 mol/L |
| `periodic\dilute({2,0.1,0.5,0})` | 0.4 L |
| `periodic\ph({1,0.001})` | pH 3 |

Also verify ESC cancellation, invalid numeric inputs, all gas/dilution unknown selections, all four pH modes, nested brackets, multiple hydrate segments, repeated runs, and clean installation. Verify temporary variables are removed on normal exits.

## Quality-of-life regression (2026-11-29)

The author reported that all folder-preservation, cleanup, alternate-spelling and calculation tests in the seven-program test package passed on the original TI-89. Revised Ds and Rg database entries also passed hardware tests.

Final display-name check (passed, author-confirmed 2026-11-29): lookup 13, Al, aluminum and aluminium must display Aluminum; lookup 55, Cs, cesium and caesium must display Cesium; lookup sulfur and sulphur must display Sulfur. Repeat these checks as part of clean-install QA.

## Release packaging (pending)

The author confirmed the corrected `readme.89t` opens and displays correctly in the TI-89 Text Editor. The subsequent credit-only revision passes the same structural checks (52 normal-text lines including six blank lines, length fields, EOF and checksum); confirm its display as part of clean-install QA. Test the complete 15-variable group from a clean installation, then rerun the smoke tests above. No new chemistry logic is introduced in this release-preparation commit.
