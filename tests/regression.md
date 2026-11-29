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

## Release packaging (passed)

The author confirmed the corrected `readme.89t` opens and displays correctly in the TI-89 Text Editor. The subsequent credit-only revision passes the same structural checks (52 normal-text lines including six blank lines, length fields, EOF and checksum); its display was confirmed during clean-install QA. Test the complete [15-variable group](../bin/periodic.89g) (43,183 bytes; group offsets and all 15 data blocks verified) from a clean installation, then rerun the smoke tests above. No new chemistry logic is introduced in this release-preparation commit.

### Clean-install procedure

1. Back up existing calculator data, including the existing `periodic` folder. Remove only that folder and its contents, leaving unrelated variables and folders intact.
2. Transfer `bin/periodic.89g` via TI Connect to the original TI-89 running AMS 2.09. Verify the `periodic` folder is created and contains exactly 13 programs, `dat` (data), and `readme` (text). The parser helpers must be `zfrmprse` and `zsegprse`; no obsolete parser or scratch variables should be present.
3. Open the calculator README in the Text Editor and verify the revised credits, then set EXACT mode for equation-balancing tests.
4. Launch `periodic\exe()` from Home and exercise the main menu, lookup (including alternate spellings), all calculation tools, invalid inputs and ESC cancellation. Repeat the existing direct-command checks above.
5. Launch from a different working folder and verify that folder is restored on exit. Confirm `getType(periodic\zzvalid)` and `getType(periodic\zzcounts)` both return `"NONE"` after normal completion or handled errors.
6. Recheck Var-Link: exactly the 15 intended variables in `periodic` after normal completion. Report any transfer errors, unexpected entries or incorrect results before release.

## Final hardware acceptance — 2026-11-29

The author confirmed all 20 clean-installation acceptance tests passed on the original TI-89 running AMS 2.09. Tested group: `c858cf8213d37165b556152f1bf477d3be8cad9b` (Git blob SHA-1, 43,183 bytes). No defects were reported.

- [x] TI Connect transfers group without errors
- [x] Periodic folder created automatically
- [x] Exactly 15 variables present
- [x] Calculator README displays correctly, including revised credits
- [x] Main menu and About dialog
- [x] Element lookup by number, symbol and partial name
- [x] American and alternative element spellings
- [x] Molar mass, including hydrates
- [x] Mass percentage composition
- [x] Equation balancing in EXACT mode
- [x] Moles-to-grams conversion
- [x] Grams-to-moles conversion
- [x] Ideal gas law
- [x] Molarity
- [x] Dilution
- [x] All four pH/pOH modes
- [x] Invalid input handling and ESC cancellation
- [x] Original working folder preserved
- [x] Temporary variables automatically removed
- [x] Exactly 15 variables remain after testing
