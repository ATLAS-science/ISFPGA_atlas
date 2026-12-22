# The workshops

These workshops were held together with ISFPGA and have organizers of their own, so each has an atlas of its own.
Their talks are not counted as ISFPGA works.

| Workshop | Full name | With ISFPGA | Where it is |
|---|---|---|---|
| [Spatial ML](https://atlas-science.github.io/ISFPGA_atlas/spatialml/) | Workshop on Spatial Machine Learning: Architectures, Designs, EDA, and Software | 2024 | folder `spatialml/` here |
| [DS-FPGA](https://atlas-science.github.io/ISFPGA_atlas/dsfpga/) | Workshop on Domain-Specialized FPGAs | 2025, 2026 | folder `dsfpga/` here |
| [OLAF](https://atlas-science.github.io/OLAF_atlas/) | International Workshop on Overlay Architectures for FPGAs | 2016, 2017 | [OLAF_atlas](https://github.com/ATLAS-science/OLAF_atlas): the first one, in 2013, met on its own |
| [SCCM](https://atlas-science.github.io/SCCM_atlas/) | Workshop on Security for Custom Computing Machines | 2023 | [SCCM_atlas](https://github.com/ATLAS-science/SCCM_atlas): it also met with FCCM and FPL |

The data of a workshop are two tables, `<workshop>/data/sources/editions.tsv` and `items.tsv`. To rebuild one:
`ATLAS_SUB=spatialml python3 tools/import_items.py`, then `sh tools/build_workshops.sh`.
The workshop days before the symposium that had no organizers of their own (2007-2014) are sessions of ISFPGA.
