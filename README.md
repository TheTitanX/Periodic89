# Periodic Table v89.2 (Periodic89)

**By Mike Brunner (TITAN) | 1999–2026**

A periodic table reference and chemistry toolkit written in TI-BASIC for the original TI-89.

> **Development status:** v89.2 has passed feature testing on original TI-89 hardware running AMS 2.09. The scientific database audit, temporary-variable cleanup, final packaging and clean-installation regression tests are still pending. No final v89.2 release has been published.

## A little history

I originally wrote Periodic Table in 1999 while attending Largo High School. In 2026, I loaded the old program onto my 28-year-old TI-89, which still works and even has its original backup battery installed. After revisiting a bug reported in a review of the original release, I decided to fix it, update the periodic table and add features to make the program more useful to chemistry students.

## Features

- Reference database covering all 118 recognized elements, with atomic weights, selected oxidation states and electron configurations.
- Search by atomic number, symbol, full or partial element name.
- Molar mass and percentage composition, including nested groups and hydrates.
- Chemical equation balancing.
- Moles-to-grams and grams-to-moles conversions.
- Ideal gas law, molarity, dilution and pH/pOH calculations.
- Native AMS menu and input dialogs; direct Home screen commands remain available.

## Compatibility and installation

Developed and tested only on the original TI-89 running AMS 2.09. Other AMS versions and calculators (TI-89 Titanium, TI-92 Plus and Voyage 200) have not been tested. Reports of compatibility issues are welcome; please include the calculator model, AMS version, input and observed behavior.

The eventual release will contain a complete `periodic.89g` group file. Transfer it to the calculator with TI Connect or a compatible transfer utility. From the Home screen, run:

```text
periodic\exe()
```

The final group file is not yet available. Do not treat development files as a complete installation.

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

The balancer conserves atoms; it does not establish whether a reaction can actually occur. The gas law and concentration-based pH calculations are idealized. Elements without standard atomic weights are not used for molar mass calculations. The scientific data remain subject to final verification.

## Acknowledgments

Thank you to the person who reviewed the original program on ticalc.org and brought the bug to my attention. A shout-out to the Largo High School Class of 2000!

This release is dedicated to the memory of my high school chemistry teacher, Jane Lechman, who I learned passed away in 2026. Thank you, Mrs. Lechman.

Thanks also to the TI calculator programming community and ticalc.org for preserving these programs over the years.

## License

MIT — Copyright (c) 1999–2026 Mike Brunner (TITAN).
