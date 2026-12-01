# T-Cell Functional State Analysis in Chronic Lymphocytic Leukemia (CLL)

### Exploring T-cell heterogeneity through single-cell RNA sequencing and TCellSI

## Overview

The immune system plays a critical role in Chronic Lymphocytic Leukemia (CLL), but not all T cells behave in the same way. Even within the same T-cell population, cells can exhibit different functional characteristics, including cytotoxic activity, exhaustion, senescence, and quiescence.

This project investigates that functional diversity using **single-cell RNA sequencing (scRNA-seq)** data and the **TCellSI framework**.

The analysis focuses on CD4+ and CD8+ T cells from CLL patients, identifying their functional states and examining how their distribution varies before and after Ibrutinib treatment and across different clinical response groups.

The central idea is to move beyond identifying *which* immune cells are present and explore *what functional states* they exhibit.

## Research Objectives

- Characterise functional heterogeneity in CD4+ and CD8+ T cells in CLL.
- Apply TCellSI to identify and score functional states at the single-cell level.
- Examine the distribution of eight distinct T-cell functional states.
- Compare T-cell functional-state composition before and after Ibrutinib treatment.
- Investigate differences across Complete Response (CR), Partial Response (PR), and Progressive Disease (PD) groups.
- Explore marker-gene expression patterns associated with selected functional states.

## Dataset

**Source:** NCBI Gene Expression Omnibus (GEO)  
**Accession:** [GSE111014](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE111014)

The dataset contains single-cell transcriptomic profiles from CLL patients before and after Ibrutinib treatment, along with clinical response information.

The analysis focused on the annotated CD4+ and CD8+ T-cell populations.

| Dataset characteristic | Value |
|---|---:|
| T cells analysed | 6,588 |
| Genes | 19,105 |
| CD8+ T cells | 5,006 (76.0%) |
| CD4+ T cells | 1,582 (24.0%) |

## Methodology and Analysis Workflow

The project combines single-cell data processing, functional-state scoring, visualisation, and comparative analysis.

**1. Single-cell data preprocessing**

Quality assessment, filtering of low-quality cells, normalisation, highly variable gene identification, dimensionality reduction, clustering, and UMAP visualisation using Seurat.

**2. T-cell population extraction**

Selection of annotated CD4+ and CD8+ T-cell populations for downstream functional analysis.

**3. Expression matrix preparation**

Conversion of the expression matrix to TPM using gene-length information, followed by log2(TPM + 1) transformation.

**4. Functional-state prediction using TCellSI**

Application of TCellSI to calculate T-cell functional-state scores (TCSS). Each cell was assigned its dominant functional state based on its highest-scoring state.

**5. Visualisation and comparative analysis**

UMAP-based visualisation and comparison of functional-state distributions across CD4+ and CD8+ T-cell populations, treatment timepoints, individual patients, and clinical response groups.

**6. Marker-gene analysis**

Exploration of a curated panel of 21 marker genes to investigate expression patterns associated with selected functional states.

## T-Cell Functional States

TCellSI was used to characterise eight functional states:

| Functional state | Biological interpretation |
|---|---|
| Quiescence | Reduced cellular activity |
| Regulating | Immunoregulatory characteristics |
| Proliferation | Cell-cycle and proliferation-associated activity |
| Helper | Helper-associated immune functions |
| Cytotoxicity | Cytotoxic effector activity |
| Progenitor Exhaustion | Progenitor-like exhaustion characteristics |
| Terminal Exhaustion | More differentiated exhaustion characteristics |
| Senescence | Senescence-associated characteristics |

## Key Findings

The analysis revealed considerable functional heterogeneity within the CLL-associated T-cell population.

### Overall functional-state distribution

| Functional state | Cell count | Proportion |
|---|---:|---:|
| Cytotoxicity | 3,841 | 58.34% |
| Senescence | 1,537 | 23.34% |
| Quiescence | 442 | 6.71% |
| Terminal Exhaustion | 381 | 5.79% |
| Proliferation | 265 | 4.02% |
| Progenitor Exhaustion | 113 | 1.72% |
| Regulating | 3 | 0.05% |
| Helper | 2 | 0.03% |

Cytotoxicity was the dominant functional state, followed by Senescence. Together, these two states accounted for the majority of the analysed T-cell population.

### Pre- and post-Ibrutinib comparison

The distribution of functional states differed between the two treatment timepoints.

| Functional state | Pre-treatment | Post-treatment |
|---|---:|---:|
| Cytotoxicity | 47.6% | 62.6% |
| Senescence | 29.3% | 21.0% |
| Quiescence | 8.7% | 5.9% |
| Terminal Exhaustion | 7.8% | 5.0% |
| Proliferation | 4.5% | 3.8% |
| Progenitor Exhaustion | 2.2% | 1.5% |

The analysis also showed a change in the relative representation of T-cell subsets:

- CD4+ T cells: 17.5% before treatment to 26.7% after treatment.
- CD8+ T cells: 82.5% before treatment to 73.3% after treatment.

### Clinical response group analysis

Functional-state distributions were further examined across CR, PR, and PD groups.

| Functional state | CR (Pre → Post) | PR (Pre → Post) | PD (Pre → Post) |
|---|---:|---:|---:|
| Cytotoxicity | 54.8% → 29.2% | 46.9% → 39.4% | 46.5% → 64.6% |
| Senescence | 21.0% → 19.5% | 33.7% → 36.0% | 20.0% → 20.3% |
| Terminal Exhaustion | 3.2% → 27.4% | 5.8% → 4.9% | 15.3% → 4.4% |
| Quiescence | 14.0% → 10.6% | 6.7% → 9.9% | 12.1% → 5.6% |

These comparisons highlight differences in T-cell functional-state composition across clinical response groups and treatment timepoints.

*The findings represent descriptive comparisons and should not be interpreted as evidence of direct causal effects of treatment.*

## Marker-Gene Analysis

A curated panel of **21 marker genes** was examined to explore gene-expression patterns associated with T-cell functional states.

Some of the genes investigated included:

- **Cytotoxicity:** GZMB, GNLY, PRF1, NKG7, FGFBP2
- **Quiescence:** FOXP1, KLF2

Marker-gene expression was explored using differential expression results and visualisation approaches, including dot plots.

## Technologies and Tools

| Technology | Application |
|---|---|
| R | Statistical computing and analysis |
| Seurat | Single-cell RNA-seq processing and visualisation |
| TCellSI | T-cell functional-state scoring |
| biomaRt | Gene annotation and gene-length retrieval |
| ggplot2 | Data visualisation |
| patchwork | Combining analytical plots |
| NCBI GEO | Public transcriptomic dataset |

## Research Significance

This project demonstrates the application of single-cell transcriptomic analysis to an immuno-oncology research question.

By combining T-cell functional-state scoring with treatment-wise and clinical-response comparisons, the work explores how computational approaches can provide a more detailed understanding of immune-cell heterogeneity in CLL.

## Research Acknowledgement

This research work was conducted at **CSIR–Institute of Genomics and Integrative Biology (CSIR-IGIB), New Delhi**, under the guidance of **Dr. Sherry Bhalla**.

I am grateful for the opportunity, guidance, and support received during this research work.