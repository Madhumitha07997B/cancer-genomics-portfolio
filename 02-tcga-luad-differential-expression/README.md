# Project 2: Differential Gene Expression & Pathway Enrichment in Lung Adenocarcinoma (TCGA LUAD)

## Overview
Transcriptomic differential gene expression (DGE) analysis comparing **Advanced-Stage (Stage III/IV, n = 110)** vs. **Early-Stage (Stage I, n = 275)** Lung Adenocarcinoma tumors from the TCGA PanCancer Atlas cohort (385 matched patients, 17,351 active genes).

## Methodology
- **Data Normalization:** RSEM mRNA expression counts transformed via $\log_2(\text{RSEM} + 1)$ and filtered for active transcripts ($\text{mean } \log_2 \text{ expression} > 1.0$).
- **Statistical Testing:** Two-sided Welch's $t$-test comparing Advanced vs. Early-Stage expression with Benjamini–Hochberg False Discovery Rate (FDR) correction.
- **Significance Thresholds:** $\text{FDR (padj)} < 0.05$ and $|\log_2\text{FC}| > 0.5$.
- **Pathway Enrichment:** Gene Ontology (GO Biological Process 2023) over-representation analysis via `gseapy` (Enrichr).

## Key Findings
- **399 Differentially Expressed Genes Identified:** **84 upregulated** and **315 downregulated** in Advanced-Stage LUAD.
- **Hyper-Proliferative Mitotic Signature (Upregulated):** Key mitotic regulators (`MKI67`, `CCNB1`, `FOXM1`, `ANLN`, `KIF11`, `RRM2`) are significantly elevated in Stage III/IV tumors, enriching for *Mitotic Spindle Organization*, *Mitotic Cytokinesis*, and *Cell Cycle G2/M Transition* ($\text{padj} < 10^{-5}$).
- **Adaptive Immune Exclusion (Downregulated):** B-cell and T-cell markers (`CD19`, `CD79A`, `STAP1`, `TNFRSF13B`) are sharply reduced in advanced tumors, enriching for *B Cell Activation* ($\text{padj} = 0.00027$) and *T Cell Activation* ($\text{padj} = 0.0043$).

## Files
- `Project2_Differential_Gene_Expression.ipynb` — Complete Python/Colab analysis pipeline
- `luad_volcano_plot.png` — Volcano plot of 17,351 tested genes
- `luad_top30_heatmap.png` — Row Z-score expression heatmap of top 30 DGE hits across 385 patients
- `luad_pathway_enrichment.png` — GO Biological Process enrichment bar plots
- `luad_dge_results.csv` — Full statistical results table ($\log_2\text{FC}$, $p$-value, FDR)
