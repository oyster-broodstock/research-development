### DESCRIPTION

Data folder for oysters ~70mm in length exposed to 36C for 4hrs.

Oysters were submerged in ~100mL of resazurin working solution in 16oz plastic cups.

The temperature of the solution in each cup was measured with an infrared temperature "gun" every 30mins.

Every 30mins, 200uL of resazurin solution was transferred from each cup to an individual well in a 96-well plate. The plate(s) were stored at 4<sup>o</sup>C until the end of the 4hr experiment and then fluorescence was measured using an Synergy HTX plate reader (Agilent).

NOTE: Plates were read in the same plate reader session as the 40mm plates (`plate-C` = Plate 3, `plate-D` = Plate 4), so the "Experiment File Path" in the plate reader exports refers to `20261120-mgig-40mm-36C\plate-A-96well.xpt`.

NOTE: Shell area measurements were made by hand-drawing an ellipse around each oyster in ImageJ (`images/70mm-morphometrics-ImageJ.jpg`). ImageJ's "Analyze Particles" function could not be used because the oysters and their ID numbers were too close together in the image for the particles to be separated properly.
---

### FILES

- `layout.csv`: Plate layout/metadata. One row per well of `plate-C` and `plate-D` (columns `01`-`10` = oysters 1-10, column `11` = blank, column `12` empty). Rows `A`-`H` of `plate-C` hold the 0.0hr-3.5hr samples; row `A` of `plate-D` holds the 4.0hr samples. Columns:

  - `plate_ID`: Plate identifier.
  - `plate_well`: Well position.
  - `is_blank`: `TRUE` if the well is a resazurin-only blank (no oyster).
  - `size_class.group`: Oyster size class.
  - `treatment.group`: Temperature treatment (`36C`).
  - `sample_ID.group`: Oyster sample ID.
  - `exclude_from_analysis`, `exclude_reason`: Flag and reason for excluding a well from analysis.
  - `width_mm.measurement`, `length_mm.measurement`, `weight_mg.measurement`: Oyster morphometrics (not recorded).
  - `area_mm2.measurement`: Shell area (mm<sup>2</sup>) from `sizes-ImageJ.csv`.
  - `imageJ_ID`: Oyster ID in `sizes-ImageJ.csv` and `images/70mm-morphometrics-ImageJ.jpg`.

- `plate-C-96well.txt`: Synergy HTX plate reader export (tab-delimited, CRLF line endings) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-C` (0.0hr-3.5hr samples).

- `plate-D-96well.txt`: Synergy HTX plate reader export (tab-delimited, CRLF line endings) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-D` (4.0hr samples).

- `sizes-ImageJ.csv`: ImageJ shell measurements for each oyster, indexed by ImageJ ID. Measurements are from hand-drawn ellipses (see NOTE above). Columns: `Area` (ellipse area, mm<sup>2</sup>), `Major` and `Minor` (ellipse major/minor axis lengths, mm), `Angle` (ellipse angle, degrees).

- `temps-70mm.csv`: Infrared temperature measurements of each cup. Columns: `plate_ID`, `plate_well`, `timepoint_hr`, `temp_C.measurement` (&deg;C).
