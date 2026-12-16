# Project 3: Multi-Omics Copy Number Alteration (CNA) & mRNA Expression Integration in Breast Cancer (TCGA BRCA)

## Overview
Multi-omics integration linking somatic DNA Copy Number Alterations (GISTIC2 discrete calls) with matched RNA-seq transcript abundance across **1,068 Breast Invasive Carcinoma patients** from the TCGA PanCancer Atlas cohort.

## Methodology
- **Cohort Alignment:** Intersected somatic copy-number profiles (`data_cna.txt`) and batch-normalized RSEM mRNA expression matrices (`data_mrna_seq_v2_rsem.txt`) across `n = 1,068` matched tumor samples.
- **Target Driver Panel:** Evaluated five canonical breast cancer drivers spanning amplified oncogenes (`ERBB2`, `MYC`, `CCND1`) and deleted tumor suppressors (`CDKN2A`, `PTEN`).
- **Statistical Analysis:** Quantified monotonic gene-dosage relationships using **Spearman rank correlation ($\rho$)** and non-parametric **Kruskal–Wallis tests** across GISTIC2 states (`-2` Deep Deletion, `-1` Shallow Deletion, `0` Diploid, `+1` Gain, `+2` High Amplification).

## Key Findings
- **Strong Monotonic Gene-Dosage Coupling Across All 5 Drivers ($p < 10^{-13}$):** Every tested oncogene and tumor suppressor demonstrated highly significant transcriptional scaling with somatic copy-number state.
- **`ERBB2` (HER2) Amplification Spike ($\rho = 0.666$, $p = 5.03 \times 10^{-138}$):** High-level `ERBB2` amplification (`+2`, 11.4% of cohort, $n = 122$) drives a dramatic shift in median mRNA expression from `12.8` (Diploid) to `>16.4` $\log_2(\text{RSEM} + 1)$ ($>12\times$ linear transcript increase), with zero homozygous deletions (`n = 0`).
- **Tumor Suppressor Loss (`CDKN2A`, `PTEN`):** Homozygous and hemizygous copy-number deletions produce proportional transcriptional downregulation ($p < 10^{-21}$).

## Files
- `Project3_MultiOmics_CNA_Expression.ipynb` — End-to-end Python multi-omics alignment, statistical testing, and visualization notebook
- `brca_erbb2_cna_dosage.png` — High-resolution boxplot + patient strip plot of `ERBB2` copy-number dosage
- `brca_multi_gene_cna_mrna.png` — Comparative 5-gene multi-omics panel (`ERBB2`, `MYC`, `CCND1`, `CDKN2A`, `PTEN`)
- `brca_cna_mrna_stats.csv` — Summary statistics table ($\rho$, Spearman $p$-value, Kruskal–Wallis $p$-value, amplification/deletion frequencies)
