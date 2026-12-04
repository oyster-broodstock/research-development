### DESCRIPTION

Analysis code. Each R Markdown (`.Rmd`) file reads from [`../data/`](../data/) and writes its results to a matching subdirectory of [`../outputs/`](../outputs/) (named after the `.Rmd`).

Knitting an `.Rmd` also produces a GitHub-readable `.md` report and a `<name>_files/` directory holding that report's figures.

---

### FILES

- `01.00-resazurin-20261120-mgig-10mm-36C.Rmd`: Resazurin metabolic assay analysis for ~10mm *Magallana gigas* exposed to 36C (data: `../data/UW/raw/resazurin/20261120-mgig-10mm-36C/`).

- `01.00-resazurin-20261120-mgig-40mm-36C.Rmd`: Same analysis for ~40mm oysters (data: `../data/UW/raw/resazurin/20261120-mgig-40mm-36C/`).

- `01.00-resazurin-20261120-mgig-70mm-36C.Rmd`: Same analysis for ~70mm oysters (data: `../data/UW/raw/resazurin/20261120-mgig-70mm-36C/`).

- `02.00-resazurin-lifestage-comparisons.Rmd`: Runs the three `01.00` analyses together and compares size classes (life stages): 10mm vs 40mm vs 70mm. Includes Welch and log-AUC sensitivity analyses and a Conclusions section.

- `*.md`, `*_files/`: Knitted reports and their figures (generated; re-knit the `.Rmd` to update).
