# Periodic Table v89.2 (Periodic89)

**By Michael Brunner (Titan_X)**

Originally developed in 1999 • Revised in 2026

Copyright (c) 1999–2026 Mike Brunner (TITAN).

A periodic table reference and chemistry toolkit written in TI-BASIC for the original TI-89.

> **Status:** v89.2 passed all 20 clean-installation acceptance tests on the original TI-89 (AMS 2.09) on November 29, 2026. The [final distribution ZIP](release/period89.zip) is available; see [release notes](release/RELEASE_NOTES.md). Published on ticalc.org on December 1, 2026: [official archive download](https://www.ticalc.org/archives/files/fileinfo/111/11193.html).

## A little history

I originally wrote Periodic Table in 1999 while attending Largo High School. In 2026, I loaded the old program onto my 28-year-old TI-89, which remarkably still works and has its original backup battery installed. After revisiting a bug reported in a review of the original release, I decided to fix it, update the periodic table and add features to make the program more useful to chemistry students.

The original Periodic Table v89.0 was published on ticalc.org on February 18, 2000. The [same archive entry](https://www.ticalc.org/archives/files/fileinfo/111/11193.html) was updated to v89.2 on December 1, 2026, retaining its historical download record and review. An unchanged copy of the original distribution is preserved in [archive/v89.0](archive/v89.0/).

The [original TI-92 release, Periodic Table v92.0](archive/v92.0/), is preserved as originally distributed. It is a historical release and will not receive the features and fixes introduced in v89.2.

### CD distribution

| Edition | Included releases |
| --- | --- |
| [2001 ticalc.org compilation CD, revision B](https://archive.org/details/ticalc-org-cd) | [TI-89 v89.0](https://archive.org/download/ticalc-org-cd/ticalc_org_rev_b.iso/archives%2F89%2Fbasic%2Fscience%2Fperiod89.zip%2Freadme.txt) and [TI-92 v92.0](https://archive.org/download/ticalc-org-cd/ticalc_org_rev_b.iso/archives%2F92%2Fbasic%2Fscience%2Fperiod92.zip%2Freadme.txt) |

Texas Instruments distributed this compilation with its TI-Fun Kit and Connectivity Value Kit.

## Features

- Reference database covering all 118 recognized elements, with atomic weights, selected oxidation states and electron configurations.
- Case-insensitive search by atomic number, symbol, full or partial name; alternate spellings accepted.
- Molar mass and percentage composition, including nested groups and hydrates.
- Chemical equation balancing.
- Moles-to-grams and grams-to-moles conversions.
- Ideal gas law, molarity, dilution and pH/pOH calculations.
- Native AMS menu and input dialogs; direct Home screen commands remain available.
- Restores the original working folder and removes formula-parser temporary variables on normal exits.

## Screenshots

Captured on the original TI-89 (AMS 2.09), at native 160 × 100 resolution.

| Main menu | Element information | Element details |
| --- | --- | --- |
| [![Main menu](screenshots/01-main-menu.png)](screenshots/01-main-menu.png)<br>Main tool selection | [![Element information](screenshots/04-element-info.png)](screenshots/04-element-info.png)<br>Tungsten, atomic number 74 | [![Element details](screenshots/05-element-details.png)](screenshots/05-element-details.png)<br>Tungsten oxidation states and electron configuration |

| Molar mass | Equation balancing | Ideal gas law |
| --- | --- | --- |
| [![Molar mass](screenshots/07-molar-mass.png)](screenshots/07-molar-mass.png)<br>Copper sulfate pentahydrate: 249.677 g/mol | [![Equation balancing](screenshots/09-balance.png)](screenshots/09-balance.png)<br>Balanced propane combustion | [![Ideal gas law](screenshots/13-gas-law.png)](screenshots/13-gas-law.png)<br>Calculate the volume of 1 mol of an ideal gas at 1 atm and 273.15 K: 22.414 L. |

[View all 17 screenshots](screenshots/README.md).

## Compatibility and installation

**[Download Periodic Table v89.2 (period89.zip)](release/period89.zip)**

Developed and tested only on the original TI-89 running AMS 2.09. Other AMS versions and calculators (TI-89 Titanium, TI-92 Plus and Voyage 200) have not been tested. Reports of compatibility issues are welcome; please include the calculator model, AMS version, input and observed behavior.

The complete [periodic.89g](bin/periodic.89g) group file passed clean-installation testing (43,183 bytes). Back up any existing Periodic folder before replacing it. Transfer the group to the calculator with TI Connect or a compatible transfer utility. From the Home screen, run:

```text
periodic\exe()
```

The group contains all 15 required variables in the `periodic` folder. The individual [calculator program binaries](bin/), [audited database](data/dat.89c), and [on-calculator README](bin/readme.89t) are available separately for development/testing. Keep all 15 calculator variables together in `periodic`.

**[Read the complete five-page PDF user guide](docs/Periodic_v89.2_README.pdf)**

All 13 [TI-BASIC sources](src/) were verified against the program bodies extracted from the hardware-tested group, with exact byte-for-byte agreement after applying TI-89 character encoding and line-ending conventions. See [binary verification details](bin/README.md) and the [regression checklist](tests/regression.md).

## Quick command reference

| Tool | Example |
| --- | --- |
| Element lookup | `periodic\lookup("Tung")` |
| Molar mass | `periodic\mass("Ca(OH)2")` |
| Mass percent | `periodic\percent("H2O")` |
| Balance equation | `periodic\balance("H2+O2=H2O")` |
| Moles to grams | `periodic\grams({"H2O",2})` |
| Grams to moles | `periodic\moles({"H2O",18.015})` |
| Ideal gas law | `periodic\gas({1,0,1,273.15})` |
| Molarity | `periodic\molar({0.5,2})` |
| Dilution | `periodic\dilute({2,0.1,0.5,0})` |
| pH/pOH | `periodic\ph({1,0.001})` |

Chemical symbols are case-sensitive in formulas. Use a period for hydrates (e.g. `CuSO4.5H2O`), and an equals sign between reactants and products. Gas-law inputs are pressure (atm), volume (L), amount (mol), temperature (K). Dilution inputs are initial molarity, initial volume (L), final molarity, final volume (L). Use exactly one zero to indicate the unknown in these two direct commands. The pH modes are 1: H+ to pH, 2: pH to H+, 3: OH- to pH at 25 °C, 4: pOH to OH-.

## Scientific notes

The balancer conserves atoms; it does not establish whether a reaction can actually occur. The gas law and concentration-based pH calculations are idealized. Elements without standard atomic weights are not used for molar mass calculations. The independent AI-assisted scientific review is documented in [data/README.md](data/README.md). The revised predicted configurations and American English display names have passed hardware tests; both spellings of Aluminum, Cesium and Sulfur remain searchable.

## Acknowledgments

Special thanks to Marguerite Marks, whose March 17, 2008 review of the original Periodic Table v89.0 on ticalc.org brought a programming error to my attention. Her feedback helped inspire me to revisit, correct, and expand this program in 2026, more than a quarter-century after I originally developed it.

A shout-out to the Largo High School class of 2000!

This release is dedicated to the memory of my high school chemistry teacher, Jane Lechman, who I learned passed away in 2026. Thank you, Mrs. Lechman.

Original research credit: Mike Brunner and Ronn Raszetnik, Jr.

Thanks also to the TI calculator programming community and ticalc.org for preserving these programs over the years.

## License

MIT — Copyright (c) 1999–2026 Mike Brunner (TITAN).
