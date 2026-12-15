`research-development/data/UW/raw/resazurin/20261208-mgig-10mm-6_well-36C_acute`

# DESCRIPTION

Twenty five _M.gigas_ oysters, ~10mm in length, were selected and submerged in 10mL of resazurin working solution in 6-well plates. The working solution was pre-heated to 36<sup>o</sup>C. Plates were incubated at 36<sup>o</sup>C for a total of 4hrs. After the 4hr incubation, plates were left at room temperature and measured at ~48hrs.

The temperature of a dedicated well was measured with an infrared temperature "gun" every 30mins.

The fluorescence was measured every 30mins using a Synergy HTX plate reader (Agilent).

This was performed in tandem with a set (n=25) of similarly sized _M.gigas_ oysters, but in 12-well plates (resazurin volume per well = 4mL). The goals of these were two-fold:

1. Attempt to determine the linear range of resazurin (resorufin) fluorescence.

2. Assess impact of oyster/volume ratio on ability to detect resazurin (resorufin) fluorescence.

---

# FILES

- `Experiment1.xpt`: Plate reader experiment file (binary) containing all plate reads for this experiment. Source of the `plate-*.txt` exports.

- `layout.csv`: Plate layout/metadata. One row per well. Plates `plate-A` - `plate-E` each have five oysters (wells `A01`-`B02`) and one blank (`B03`); oysters 1 - 25. Columns:

  - `plate_ID`: Plate identifier.
  - `plate_well`: Well position.
  - `timepoint_hr`: Empty; each layout applies to all timepoints (timepoints are in the `plate-*.txt` file names).
  - `is_blank`: `TRUE` if the well is a resazurin-only blank (no oyster).
  - `size_class.group`: Oyster size class.
  - `treatment.group`: Temperature treatment (`36C`).
  - `sample_ID.group`: Oyster sample ID. Matches the handwritten numbers in `images/20261208-oysters.jpg`.
  - `exclude_from_analysis`, `exclude_reason`: Flag and reason for excluding a well from analysis.
  - `width_mm.measurement`, `length_mm.measurement`, `weight_mg.measurement`: Oyster morphometrics (not recorded).
  - `area_mm2.measurement`: Shell area (mm<sup>2</sup>) from `sizes-area-ImageJ.csv`.
  - `imageJ_ID`: Oyster ID in `sizes-area-ImageJ.csv` and `images/20261208-oysters-ImageJ.jpg`. ImageJ numbering is independent of `sample_ID.group`.

- `plate-A-T0.0.txt` - `plate-A-T4.0.txt`, `plate-A-T48.0.txt`: Synergy HTX plate reader exports (tab-delimited) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-A` at each 30min timepoint (0.0hr to 4.0hr) and at ~48hrs. File name suffix is the nominal timepoint in hours; the actual read date/time is in each file.

- `plate-B-T0.0.txt` - `plate-B-T4.0.txt`, `plate-B-T48.0.txt`: Synergy HTX plate reader exports (tab-delimited) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-B` at each 30min timepoint (0.0hr to 4.0hr) and at ~48hrs. File name suffix is the nominal timepoint in hours; the actual read date/time is in each file.

- `plate-C-T0.0.txt` - `plate-C-T4.0.txt`, `plate-C-T48.0.txt`: Synergy HTX plate reader exports (tab-delimited) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-C` at each 30min timepoint (0.0hr to 4.0hr) and at ~48hrs. File name suffix is the nominal timepoint in hours; the actual read date/time is in each file.

- `plate-D-T0.0.txt` - `plate-D-T4.0.txt`, `plate-D-T48.0.txt`: Synergy HTX plate reader exports (tab-delimited) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-D` at each 30min timepoint (0.0hr to 4.0hr) and at ~48hrs. File name suffix is the nominal timepoint in hours; the actual read date/time is in each file.

- `plate-E-T0.0.txt` - `plate-E-T4.0.txt`, `plate-E-T48.0.txt`: Synergy HTX plate reader exports (tab-delimited) of fluorescence (Ex: 528/20, Em: 590/20) for `plate-E` at each 30min timepoint (0.0hr to 4.0hr) and at ~48hrs. File name suffix is the nominal timepoint in hours; the actual read date/time is in each file.

- `sizes-area-ImageJ.csv`: ImageJ shell area measurements (`Area`, mm<sup>2</sup>), indexed by ImageJ ID (unnamed first column). Includes all 50 oysters from both the 6-well and 12-well experiments.

- `temps.csv`: Infrared temperature measurements of the resazurin-only blank well `B03` of each plate at each timepoint. The 2.5hr temperatures were not recorded. Columns: `plate_ID`, `plate_well`, `timepoint_hr`, `temp_C.measurement` (&deg;C).
