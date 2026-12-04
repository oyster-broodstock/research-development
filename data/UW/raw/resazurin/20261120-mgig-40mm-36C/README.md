### DESCRIPTION

Data folder for oysters ~40mm in length exposed to 36C for 4hrs.

Oysters were submerged in ~100mL of resazurin working solution in 16oz plastic cups.

The temperature of the solution in each cup was measured with an infrared temperature "gun" every 30mins.

Every 30mins, 200uL of resazurin solution was transferred from each cup to an individual well in a 96-well plate. The plate(s) were stored at 4<sup>o</sup>C until the end of the 4hr experiment and then fluorescence was measured using an Synergy HTX plate reader (Agilent).

---

### FILES

- `layout.csv`: Plate layout/metadata. One row per well of `plate-A` and `plate-B` (columns `01`-`10` = oysters 1-10, column `11` = blank, column `12` empty). Rows `A`-`H` of `plate-A` hold the 0.0hr-3.5hr samples; row `A` of `plate-B` holds the 4.0hr samples. Columns:

  - `plate_ID`: Plate identifier.
  - `plate_well`: Well position.
  - `is_blank`: `TRUE` if the well is a resazurin-only blank (no oyster).
  - `size_class.group`: Oyster size class.
  - `treatment.group`: Temperature treatment (`36C`).
  - `sample_ID.group`: Oyster sample ID.
  - `exclude_from_analysis`, `exclude_reason`: Flag and reason for excluding a well from analysis.
  - `width_mm.measurement`, `length_mm.measurement`, `weight_mg.measurement`: Oyster morphometrics (not recorded).
  - `area_mm2.measurement`: Shell area (mm<sup>2</sup>) from `sizes-ImageJ.csv`.
  - `imageJ_ID`: Oyster ID in `sizes-ImageJ.csv` and `images/40mm-morphometrics-ImageJ.jpg`.

- `plate-A-96well.txt`: Synergy HTX plate reader export (tab-delimited, CRLF line endings) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-A` (0.0hr-3.5hr samples).

- `plate-B-96well.txt`: Synergy HTX plate reader export (tab-delimited, CRLF line endings) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-B` (4.0hr samples).

- `sizes-ImageJ.csv`: ImageJ shell area measurements (`Area`, mm<sup>2</sup>) for each oyster, indexed by ImageJ ID.

- `temps-40mm.csv`: Infrared temperature measurements of each cup. Columns: `plate_ID`, `plate_well`, `timepoint_hr`, `temp_C.measurement` (&deg;C).
