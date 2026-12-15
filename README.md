# Cancer Genomics & Bioinformatics Portfolio

End-to-end clinical oncology and transcriptomics projects analyzing large-scale patient cohorts from **The Cancer Genome Atlas (TCGA PanCancer Atlas)** using Python.

## Projects

| # | Project | Dataset & Cohort | Methods & Tools | Key Biological Findings |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [**Breast Cancer Subtype & Driver Mutation Survival Analysis**](./01-tcga-breast-cancer-subtypes) | TCGA BRCA (`n = 1,084` patients) | Python, `pandas`, `scipy`, `lifelines` (Kaplan-Meier, Log-Rank test) | Characterized `TP53` and `PIK3CA` mutation enrichment across Basal-like vs. Luminal subtypes and evaluated overall survival stratification (`p = 0.7876`). |
| **02** | [**Differential Gene Expression & Pathway Enrichment in Lung Adenocarcinoma**](./02-tcga-luad-differential-expression) | TCGA LUAD (`n = 385` matched Stage I vs. III/IV patients; `17,351` genes) | Python, `scipy` (Welch's $t$-test), `statsmodels` (Benjamini–Hochberg FDR), `gseapy` (Enrichr), `seaborn` | Identified **399 DEGs** (84 upregulated, 315 downregulated): advanced tumors upregulate mitotic spindle/cell-cycle drivers (`MKI67`, `CCNB1`, `FOXM1`, `ANLN`) while downregulating B-cell/T-cell immunity (`CD19`, `CD79A`, `STAP1`). |

## Technical Stack
- **Languages & Environments:** Python 3, Google Colab, GitHub
- **Statistical & Genomic Libraries:** `pandas`, `numpy`, `scipy`, `statsmodels`, `lifelines`, `gseapy`
- **Data Visualization:** `matplotlib`, `seaborn` (Kaplan-Meier curves, Volcano plots, Row Z-score Expression Heatmaps, Pathway Enrichment bar plots)
- **Data Repositories:** cBioPortal for Cancer Genomics (TCGA PanCancer Atlas)

