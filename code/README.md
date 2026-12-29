### DESCRIPTION

Analysis code. Each R Markdown (`.Rmd`) file reads from [`../data/`](../data/) and writes its results to a matching subdirectory of [`../outputs/`](../outputs/) (named after the `.Rmd`).

Knitting an `.Rmd` also produces a GitHub-readable `.md` report and a `<name>_files/` directory holding that report's figures.

---

### FILES

- `01.00-resazurin-20261120-mgig-10mm-36C.Rmd`: Resazurin metabolic assay analysis for ~10mm *Magallana gigas* exposed to 36C (data: `../data/UW/raw/resazurin/20261120-mgig-10mm-36C/`).

- `01.00-resazurin-20261120-mgig-40mm-36C.Rmd`: Same analysis for ~40mm oysters (data: `../data/UW/raw/resazurin/20261120-mgig-40mm-36C/`).

- `01.00-resazurin-20261120-mgig-70mm-36C.Rmd`: Same analysis for ~70mm oysters (data: `../data/UW/raw/resazurin/20261120-mgig-70mm-36C/`).

- `02.00-resazurin-lifestage-comparisons.Rmd`: Runs the three `01.00` analyses together and compares size classes (life stages): 10mm vs 40mm vs 70mm. Includes Welch and log-AUC sensitivity analyses and a Conclusions section.

- `03.00-resazurin-20261208-mgig-10mm-volume-comparison.Rmd`: Compares ~10mm oysters held in 10mL (6-well plates) vs 4mL (12-well plates) of resazurin: oyster size, effect of assay volume, and evidence for the linear range of fluorescence (data: `../data/UW/raw/resazurin/20261208-mgig-10mm-6_well-36C_acute/` and `../data/UW/raw/resazurin/20261208-mgig-10mm-12_well-36C_acute/`).

- `04.00-resorufin-20261223-std_curve.Rmd`: Resorufin standard curve (0-500µM in resazurin working stock, 96-well plate, gain 35): replicate CVs, linearity, calibration model (power model) for converting RFU to µM, and detection limit (data: `../data/UW/raw/resazurin/20261223-resorufin-std_curve/`).

- `*.md`, `*_files/`: Knitted reports and their figures (generated; re-knit the `.Rmd` to update).
