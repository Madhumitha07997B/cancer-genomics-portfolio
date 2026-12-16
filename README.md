# Cancer Genomics & Bioinformatics Portfolio

End-to-end clinical oncology and transcriptomics projects analyzing large-scale patient cohorts from **The Cancer Genome Atlas (TCGA PanCancer Atlas)** using Python.

## Projects

| # | Project | Dataset & Cohort | Methods & Tools | Key Biological Findings |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [**Breast Cancer Subtype & Driver Mutation Survival Analysis**](./01-tcga-breast-cancer-subtypes) | TCGA BRCA (`n = 1,084` patients) | Python, `pandas`, `scipy`, `lifelines` (Kaplan-Meier, Log-Rank test) | Characterized `TP53` and `PIK3CA` mutation enrichment across Basal-like vs. Luminal subtypes and evaluated overall survival stratification (`p = 0.7876`). |
| **02** | [**Differential Gene Expression & Pathway Enrichment in Lung Adenocarcinoma**](./02-tcga-luad-differential-expression) | TCGA LUAD (`n = 385` matched Stage I vs. III/IV patients; `17,351` genes) | Python, `scipy` (Welch's $t$-test), `statsmodels` (Benjamini–Hochberg FDR), `gseapy` (Enrichr), `seaborn` | Identified **399 DEGs** (84 upregulated, 315 downregulated): advanced tumors upregulate mitotic spindle/cell-cycle drivers (`MKI67`, `CCNB1`, `FOXM1`, `ANLN`) while downregulating B-cell/T-cell immunity (`CD19`, `CD79A`, `STAP1`). |
| **03** | [**Multi-Omics CNA & mRNA Dosage Integration in Breast Cancer**](./03-tcga-brca-multiomics-cna) | TCGA BRCA (`n = 1,068` matched DNA + RNA-seq tumors) | Python, `pandas`, `scipy` (Spearman $\rho$, Kruskal–Wallis), `seaborn` | Demonstrated strong copy-number-driven mRNA scaling across 5 breast cancer drivers ($p < 10^{-13}$), highlighted by `ERBB2` amplification (`ρ = 0.666`, $p = 5.03 \times 10^{-138}$). |

## Technical Stack
- **Languages & Environments:** Python 3, Google Colab, GitHub
- **Statistical & Genomic Libraries:** `pandas`, `numpy`, `scipy`, `statsmodels`, `lifelines`, `gseapy`
- **Data Visualization:** `matplotlib`, `seaborn` (Kaplan-Meier curves, Volcano plots, Row Z-score Expression Heatmaps, Pathway Enrichment bar plots)
- **Data Repositories:** cBioPortal for Cancer Genomics (TCGA PanCancer Atlas)

