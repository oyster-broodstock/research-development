### DESCRIPTION

Data folder for oysters ~10mm in length exposed to 36C and fluorescence measured every 30mins for 4hrs.

Oysters were placed in 4mL of resazurin working solution in individual wells of a 12-well plate. The temperature of each well was measured with an infrared temperature "gun" every 30mins.

The fluorescence was measured every 30mins using an Synergy HTX plate reader (Agilent).

---

### FILES

- `layout.csv`: Plate layout/metadata. One row per well of `plate-F` (10 oysters in wells `A01`-`C02`, one blank in `C03`, `C04` empty). Columns:

  - `plate_ID`: Plate identifier.
  - `plate_well`: Well position.
  - `is_blank`: `TRUE` if the well is a resazurin-only blank (no oyster).
  - `size_class.group`: Oyster size class.
  - `treatment.group`: Temperature treatment (`36C`).
  - `sample_ID.group`: Oyster sample ID.
  - `exclude_from_analysis`, `exclude_reason`: Flag and reason for excluding a well from analysis.
  - `width_mm.measurement`, `length_mm.measurement`, `weight_mg.measurement`: Oyster morphometrics (not recorded).
  - `area_mm2.measurement`: Shell area (mm<sup>2</sup>) from `sizes-ImageJ.csv`.
  - `imageJ_ID`: Oyster ID in `sizes-ImageJ.csv` and `images/10mm-morphometrics-ImageJ.jpg`.

- `plate-F-T0.0.txt` - `plate-F-T4.0.txt`: Synergy HTX plate reader exports (tab-delimited, CRLF line endings) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-F` at each 30min timepoint (0.0hr to 4.0hr). File name suffix is the timepoint in hours.

- `sizes-ImageJ.csv`: ImageJ shell area measurements (`Area`, mm<sup>2</sup>) for each oyster, indexed by ImageJ ID.

- `temps-10mm.csv`: Infrared temperature measurements of each well. Columns: `plate_ID`, `plate_well`, `timepoint_hr`, `temp_C.measurement` (&deg;C).
