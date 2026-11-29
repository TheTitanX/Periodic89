# Element database

`elements.csv` is the original human-readable v89.2 development dataset. `dat.89c` is the native TI-89 data variable (`periodic\dat`) recovered from the v89.2 development archive. Both cover atomic numbers 1–118.

The native variable stores five columns in atomic-number order: name, symbol, abridged standard atomic weight or bracketed isotope mass numbers, selected oxidation states, and ground-state electron configuration. The atomic number is the 1-based row index. All 590 stored field values were compared against the CSV and matched exactly; the native file checksum was also verified. The independent AI-assisted review reported on 2026-11-28 found no discrepancies in names, symbols or atomic weights and recommended revising two predicted configurations. This confirms parity with the recovered development binary, not a fresh export from the physical calculator.

For the scientific audit, use IUPAC and CIAAW for names, symbols and weights, and appropriate authoritative references for oxidation states, isotopes and electron configurations. Bracketed mass numbers are not standard atomic weights; predicted configurations and unevaluated oxidation states are marked as such. The two predicted configurations were revised in both files after the review. All 590 stored fields were rechecked against the revised CSV; only the electron configurations of elements 110 and 111 changed. Native file and column lengths and checksum were recalculated and verified. Hardware verification of the revised Ds and Rg configurations passed on the original TI-89.

## Scientific audit — 2026-11-28

| Element | Previous prediction | Adopted prediction |
| --- | --- | --- |
| Darmstadtium (110) | [Rn] 5f14 6d9 7s1 | [Rn] 5f14 6d8 7s2 |
| Roentgenium (111) | [Rn] 5f14 6d10 7s1 | [Rn] 5f14 6d9 7s2 |

Both entries retain `(pred.)`. Published tables disagree; these are adopted theoretical predictions, not corrections to experimentally established configurations. For context, the [2017 NIST periodic table](https://www.nist.gov/system/files/documents/2017/02/02/periodic-table-2017-nocrop.pdf) lists both adopted configurations, whereas the [2024 NIST table](https://www.nist.gov/system/files/documents/2024/06/25/NIST_periodictable_June24_iupac.pdf) lists the previous ones. The relativistic calculation by [Kaygorodov et al., Phys. Rev. A 105, 062805 (2022)](https://doi.org/10.1103/PhysRevA.105.062805) supports the adopted neutral Rg ground-state configuration. No atomic weights, oxidation states, names or symbols were changed in the scientific-audit revision.

## Display-name convention — 2026-11-29

Use American English display names: Aluminum (13), Cesium (55), and Sulfur (16). The tested lookup also accepts aluminium, caesium and sulphur, including partial matches. The fixed-width internal lookup index intentionally retains its existing canonical search strings to preserve the hardware-tested implementation. Only the two display-name strings were changed in this database revision. All 590 values match the CSV, and binary lengths and checksum were verified. Hardware confirmation of the new display names passed on the original TI-89 (AMS 2.09) on 2026-11-29.
