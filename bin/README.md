# Native TI-89 program files

The 13 `.89p` files are byte-for-byte identical to the tested development binaries; each corresponding source in `../src/` matches its archived source hash. The audited database is in [`../data/dat.89c`](../data/dat.89c). `readme.89t` is a finalized calculator text variable. All 52 lines (including six blank lines) have the normal-text line-type byte (0x20), and the decoded text matches `../docs/calculator-readme.txt`. The file and payload lengths, EOF markers and checksum were verified. The author confirmed correct Text Editor display of the fixed 50-line version on the original TI-89. This credit-only revision uses the same verified encoding; its display was verified during clean-install QA. All variables belong in the `periodic` folder. The combined [`periodic.89g`](periodic.89g) group is assembled and structurally verified. All 20 clean-installation acceptance tests passed on November 29, 2026 (original TI-89, AMS 2.09).

| Program | Git blob SHA-1 |
| --- | --- |
| balance.89p | `8936f8e5da425cc0c492cbd8bfafdbd72fb3ce6a` |
| dilute.89p | `5ac0d81b8b8b20e93c1d324d4e30cbd8fbd4ae0e` |
| exe.89p | `5dd69d0537ed49cf086652b3e02219247ea21c58` |
| gas.89p | `4b6e055be778ac22eed4021b87f2f86dd8530956` |
| grams.89p | `d6a3fa913fbc4f169c1cdd359add344b182ea608` |
| lookup.89p | `5a37984c65a0c2fc043a30fe5d654ee64312f29c` |
| mass.89p | `af4d0184f78381481e7bfb40f4f0971fea25c0cb` |
| molar.89p | `82698b751d833193ca49079b909c5d3b88918c66` |
| moles.89p | `e1016270d225326445bfd3d15f298ee370295e23` |
| percent.89p | `7cd52e49259124a2d3acb1a4ccd5b1a6f7182487` |
| ph.89p | `db7b2c25c26508f13c4f0e1a3f0c19e4ec7d8e42` |
| zfrmprse.89p | `fdfa705b7dc18393ac29546cba240f5047d8bff8` |
| zsegprse.89p | `0ed6d1bda0404b5e758f38ea8bd42873feab8cf0` |

README text variable Git blob SHA-1: `b1d83ef483bfbcb495f438a4e868e52e391db66e`.

## Complete hardware-validated group

- File: [periodic.89g](periodic.89g), 43,183 bytes
- Git blob SHA-1: `c858cf8213d37165b556152f1bf477d3be8cad9b`
- One explicit folder entry (`periodic`), 15 variable entries, all unarchived/unlocked.
- Contains all 13 programs listed above, the final `dat.89c` and the revised `readme.89t`. No obsolete programs or scratch variables.
- Every variable data block, including its length field and checksum, matches its corresponding committed standalone file byte-for-byte. Group signature, variable offsets, folder count and total file length were verified against the [TI-89 group file format](https://merthsoft.com/linkguide/ti89/fformat.html).

This is the final hardware-validated group, included unchanged in the v89.2 distribution. The standalone files remain the canonical inputs to the group; no executable code or scientific data was changed during assembly.
