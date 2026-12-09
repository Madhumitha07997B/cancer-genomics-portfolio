# cancer-genomics-portfolio
## Breast Cancer Subtype & Mutation Analysis (TCGA PanCancer Atlas)

In this project, I analyzed clinical and mutation data from **1,084 breast invasive carcinoma patients** (TCGA PanCancer Atlas) using Python (`pandas`, `matplotlib`, and `seaborn`) to see how tumor subtypes relate to patient age and key driver mutations (`TP53` and `PIK3CA`).

### What I Found
* **Diagnosis Age:** Invasive Ductal Carcinoma made up ~72% of the samples. Comparing molecular subtypes showed that **Basal-like (`BRCA_Basal`)** tumors tend to be diagnosed at a younger median age than **Luminal A (`BRCA_LumA`)** tumors.
* **TP53 vs. PIK3CA Mutations:**
  * **`TP53`** was mutated in most **Basal-like** samples (153 out of 171 patients, ~89.5%), while staying normal in most **Luminal A** samples (446 out of 499 patients).
  * **`PIK3CA`** showed the opposite pattern—mutated in nearly half of **Luminal A** samples (237 out of 499 patients, ~47.5%), but rare in **Basal-like** samples (only 12 out of 171 patients).

### Charts

#### Diagnosis Age by Molecular Subtype
![Diagnosis Age by Subtype](subtype_diagnosis_age.png)

#### TP53 Mutations by Subtype
![TP53 Mutation Status by Subtype](tp53_by_subtype.png)

#### PIK3CA Mutations by Subtype
![PIK3CA Mutation Status by Subtype](PIK3CA_by_subtype.png)

### Files
* **Code Notebook:** [Day1_First_Cancer_Analysis.ipynb](Day1_First_Cancer_Analysis.ipynb)
* **Dataset:** TCGA Breast Invasive Carcinoma (PanCancer Atlas) from cBioPortal
* **Survival Analysis:** Kaplan–Meier analysis across 1,066 patients with complete follow-up (`lifelines`) showed no statistically significant difference in overall survival when stratifying by `TP53` mutation status alone (log-rank $p = 0.7876$), reflecting heavy right-censoring (916 living vs. 150 deceased) and subtype confounding across early-relapsing Basal-like tumors versus late-relapsing Luminal tumors.

#### Overall Survival by TP53 Mutation Status
![TP53 Kaplan-Meier Survival](tp53_survival_km.png)

#### Overall Survival Across Molecular Subtypes
![Subtype Kaplan-Meier Survival](subtype_survival_km.png)
