# Element database

`elements.csv` is the original human-readable v89.2 development dataset. `dat.89c` is the native TI-89 data variable (`periodic\dat`) recovered from the v89.2 development archive. Both cover atomic numbers 1–118.

The native variable stores five columns in atomic-number order: name, symbol, abridged standard atomic weight or bracketed isotope mass numbers, selected oxidation states, and ground-state electron configuration. The atomic number is the 1-based row index. All 590 stored field values were compared against the CSV and matched exactly; the native file checksum was also verified. The scientific accuracy of these values is pending independent review. This confirms parity with the recovered development binary, not a fresh export from the physical calculator.

For the scientific audit, use IUPAC and CIAAW for names, symbols and weights, and appropriate authoritative references for oxidation states, isotopes and electron configurations. Bracketed mass numbers are not standard atomic weights; predicted configurations and unevaluated oxidation states are marked as such. No data corrections have been applied in this import.
