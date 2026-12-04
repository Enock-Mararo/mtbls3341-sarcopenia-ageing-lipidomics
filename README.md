# MTBLS3341 Sarcopenia & Ageing Metabolome/Lipidome Analysis

Exploratory R Markdown workflow analyzing MetaboLights study **MTBLS3341** (F1–F19, older adults aged 74–98) with limma, PCA, and faceted dot plots separating **Lipidome** and **Other Metabolites**.

## Repository Contents
- MTBLS3341_Local_Analysis.Rmd — Self-contained R Markdown workflow (uses current working directory).
- MTBLS3341_Local_Analysis.html — Knitted HTML report.
- igures/ — High-resolution (300 dpi) PNG figures generated during knitting.

## Key Figures

### 1. PCA Highlighting Sex and Disease Status (F1–F19)
![PCA Highlighting Sex and Disease Status](figures/pca-female-vs-male-1.png)

### 2. Sarcopenia vs. Non-Sarcopenia (Sex Excluded, Age Adjusted)
![Sarcopenia vs. Non-Sarcopenia](figures/disease-and-healthy-age-plots-1.png)

### 3. Ageing Within Non-Sarcopenia Donors Only (Per +10 Years)
![Ageing Within Non-Sarcopenia Donors Only](figures/disease-and-healthy-age-plots-2.png)

### 4. Non-Sarcopenia Age Shift vs. Sarcopenia Disease Shift
![Non-Sarcopenia Age Shift vs. Sarcopenia Disease Shift](figures/disease-and-healthy-age-plots-3.png)

## Key Notes
- **Cohort age range:** Donors in F1–F19 are older adults aged 74–98 years; there is no young control group in this dataset.
- **Exploratory scope:** Subgroup sample sizes are small ( = 19$ total cohort), so treat raw and adjusted p-values as exploratory and interpret links to ageing gene programmes as hypothesis-generating.
