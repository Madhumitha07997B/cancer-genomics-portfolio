# Project 1: Breast Cancer Subtype & Driver Mutation Survival Analysis (TCGA BRCA)

## Overview
Exploratory clinical genomics and survival analysis investigating somatic driver mutations (`TP53`, `PIK3CA`), age at diagnosis, and overall survival across molecular subtypes in **1,084 Breast Invasive Carcinoma patients** from the TCGA PanCancer Atlas cohort.

## Methodology
- **Cohort & Data Integration:** Merged clinical patient metadata (`data_clinical_patient.txt`), sample annotations (`data_clinical_sample.txt`), and somatic mutation calls (`data_mutations.txt`) across `n = 1,084` patients.
- **Subtype & Mutation Profiling:** Evaluated mutation frequencies of canonical breast cancer drivers (`TP53`, `PIK3CA`) and diagnosis age distributions across PAM50 molecular subtypes (Luminal A, Luminal B, HER2-enriched, Basal-like, Normal-like).
- **Survival Modeling:** Estimated overall survival curves using **Kaplan–Meier** estimators and tested group differences via **Log-Rank tests** (`lifelines`).

## Key Findings
- **Subtype-Specific Driver Enrichment:** `TP53` mutations are heavily enriched in aggressive **Basal-like** and **HER2-enriched** tumors, whereas `PIK3CA` mutations predominate in hormone-receptor-positive **Luminal A/B** subtypes.
- **Survival Stratification:** Evaluated overall survival trajectories across PAM50 subtypes and `TP53` mutation status (`p = 0.7876` log-rank across overall cohort follow-up), highlighting early hazard divergence vs. long-term censoring dynamics.

## Files
- `Day1_First_Cancer_Analysis.ipynb` — End-to-end Python data wrangling, mutation enrichment, and survival modeling notebook
- `tp53_by_subtype.png` — `TP53` somatic mutation frequency across PAM50 breast cancer subtypes
- `PIK3CA_by_subtype.png` — `PIK3CA` somatic mutation frequency across PAM50 breast cancer subtypes
- `subtype_diagnosis_age.png` — Age-at-diagnosis distribution across molecular subtypes
- `subtype_survival_km.png` — Kaplan–Meier overall survival curves stratified by PAM50 subtype
- `tp53_survival_km.png` — Kaplan–Meier overall survival curves comparing `TP53`-mutant vs. wild-type tumors
