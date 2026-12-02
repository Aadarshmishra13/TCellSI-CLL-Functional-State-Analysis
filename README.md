# T-Cell Functional State Analysis in Chronic Lymphocytic Leukemia (CLL)

### Single-cell transcriptomic analysis of T-cell functional heterogeneity and Ibrutinib response using TCellSI

## Overview

T cells exhibit diverse functional states that contribute to immune regulation, tumour surveillance, and treatment response. Understanding this functional heterogeneity is important for studying the immune landscape of Chronic Lymphocytic Leukemia (CLL), particularly in the context of targeted therapies such as Ibrutinib.

This project investigates T-cell functional states in CLL using single-cell RNA sequencing (scRNA-seq) data from the publicly available **GSE111014** dataset. The analysis applies **TCellSI**, a computational framework for assessing T-cell functional states through T-cell State Scores (TCSS).

The workflow combines transcriptomic preprocessing, dimensionality reduction, functional-state scoring, marker-gene expression analysis, and comparisons across treatment conditions and clinical response groups.

The objective is to characterise T-cell functional heterogeneity and explore how the distribution of inferred functional states varies before and after Ibrutinib treatment.

## Research Documentation

The project is supported by a detailed internship report documenting the research background, objectives, dataset, computational methodology, analytical workflow, results, and interpretation.

📄 **[View Internship Report (PDF)](reports/Internship%20Report.pdf)**

## Research Objectives

- Characterise the functional heterogeneity of T cells in CLL using single-cell transcriptomic data.
- Identify and quantify eight T-cell functional states using TCellSI.
- Examine the distribution of functional states across CD4+ and CD8+ T-cell populations.
- Compare inferred functional-state compositions before and after Ibrutinib treatment.
- Explore differences in functional-state distributions across Complete Response (CR), Partial Response (PR), and Progressive Disease (PD) groups.
- Examine marker-gene expression patterns associated with the inferred functional states.
- Explore how TCellSI-based state assignments compare with alternative T-cell annotation frameworks.

## Dataset

**Dataset:** GSE111014  
**Repository:** NCBI Gene Expression Omnibus (GEO)  
**Study:** Single-cell immune profiling of Ibrutinib response in CLL

The analysis included:

| Dataset characteristic | Details |
|---|---:|
| Total T cells | 6,588 |
| Genes | 19,105 |
| CD8+ T cells | 5,006 (76.0%) |
| CD4+ T cells | 1,582 (24.0%) |
| Treatment conditions | Pre-treatment and post-treatment |
| Clinical response groups | CR, PR, and PD |

The dataset was selected to investigate changes in the T-cell immune landscape associated with Ibrutinib treatment.

## Methodology

The analysis followed a computational workflow consisting of the following stages:

### 1. Data acquisition and preprocessing

- Retrieved the publicly available GSE111014 dataset.
- Processed gene-expression data for downstream single-cell analysis.
- Converted raw counts to TPM using gene-length information.
- Applied log2(TPM + 1) transformation.
- Performed quality control and filtering to prepare the expression matrix for analysis.

### 2. Single-cell analysis using Seurat

The preprocessed expression matrix was analysed using the Seurat framework.

Major steps included:

- Data normalisation and identification of highly variable genes.
- Principal Component Analysis (PCA).
- Graph-based clustering.
- Uniform Manifold Approximation and Projection (UMAP) for dimensionality reduction and visualisation.

### 3. T-cell functional-state scoring using TCellSI

TCellSI was applied to assess the functional characteristics of individual T cells.

The framework calculates T-cell State Scores (TCSS) across eight functional states. Each cell was assigned the state corresponding to its highest-scoring functional programme.

The eight functional states analysed were:

| Functional state | Description |
|---|---|
| Quiescence | Relatively inactive or resting T-cell programme |
| Regulating | Immunoregulatory functional programme |
| Proliferation | Cell-cycle and proliferation-associated activity |
| Helper | Helper-associated T-cell functional programme |
| Cytotoxicity | Cytotoxic effector-associated activity |
| Progenitor Exhaustion | Progenitor-like exhaustion-associated programme |
| Terminal Exhaustion | More differentiated exhaustion-associated programme |
| Senescence | Senescence-associated functional programme |

### 4. Marker-gene expression analysis

A curated panel of 21 marker genes was used to examine expression patterns associated with the inferred functional states.

Dot-plot visualisation was used to explore marker-gene expression across the analysed T-cell populations.

### 5. Comparative and treatment-response analysis

Functional-state distributions were examined across multiple levels:

- Overall T-cell functional-state composition.
- CD4+ and CD8+ T-cell populations.
- Pre-treatment and post-treatment samples.
- Clinical response groups: CR, PR, and PD.
- Comparative functional-state assignments across TCellSI, StarCAT, and ProjecTILs.

These analyses were used to explore differences in functional-state composition and treatment-associated patterns.

## Results and Visualisations

### 1. Overall functional-state distribution

The overall analysis identified Cytotoxicity and Senescence as the most frequently assigned functional states among the 6,588 T cells.

| Functional state | Cells | Percentage |
|---|---:|---:|
| Cytotoxicity | 3,841 | 58.34% |
| Senescence | 1,537 | 23.34% |
| Quiescence | 442 | 6.71% |
| Terminal Exhaustion | 381 | 5.79% |
| Proliferation | 265 | 4.02% |
| Progenitor Exhaustion | 113 | 1.72% |
| Regulating | 3 | 0.05% |
| Helper | 2 | 0.03% |

![Overall functional-state distribution](figures/bar_plots/overall_functional_state_distribution.png)

### 2. UMAP visualisation of functional states

UMAP was used to visualise the distribution of inferred functional states across the single-cell transcriptomic landscape.

**Combined functional-state UMAP**

![Combined functional states UMAP](figures/umap/combined_functional_states_umap.png)

**CD4+ and CD8+ cell-type distribution**

![CD4 and CD8 cell-type UMAP](figures/umap/cd4_cd8_cell_type_umap.png)

**Individual functional-state visualisations**

![Per-state functional states UMAP](figures/umap/per_state_functional_states_umap.png)

### 3. Marker-gene expression analysis

The marker-gene dot plot illustrates the expression patterns of the curated 21-gene panel across the analysed functional states.

![Functional-state marker-gene dot plot](figures/dot_plots/functional_states_marker_gene_dot_plot.png)

### 4. Pre-treatment and post-treatment comparison

The comparison of functional-state composition revealed differences between pre-treatment and post-treatment T-cell populations.

| Functional state | Pre-treatment | Post-treatment |
|---|---:|---:|
| Cytotoxicity | 47.6% | 62.6% |
| Senescence | 29.3% | 21.0% |
| Quiescence | 8.7% | 5.9% |
| Terminal Exhaustion | 7.8% | 5.0% |
| Proliferation | 4.5% | 3.8% |
| Progenitor Exhaustion | 2.2% | 1.5% |

The observed distributions showed a higher proportion of Cytotoxicity-assigned cells and a lower proportion of Senescence-assigned cells in the post-treatment group.

The CD4+ proportion increased from 17.5% before treatment to 26.7% after treatment, while the CD8+ proportion changed from 82.5% to 73.3%.

**Pre-treatment response-group composition**

![Pre-treatment response-group composition](figures/bar_plots/pre_treatment_response_group_composition.png)

**Post-treatment response-group composition**

![Post-treatment response-group composition](figures/bar_plots/post_treatment_response_group_composition.png)

**Pre-treatment versus post-treatment comparison**

![Pre-post Ibrutinib comparison](figures/bar_plots/pre_post_ibrutinib_comparison.png)

### 5. Functional-state patterns across clinical response groups

The response-group analysis explored differences in functional-state composition across Complete Response (CR), Partial Response (PR), and Progressive Disease (PD).

Some notable descriptive patterns included:

- **CR:** Cytotoxicity decreased from 54.8% to 29.2%, while Terminal Exhaustion increased from 3.2% to 27.4%.
- **PR:** Senescence increased from 33.7% to 36.0%, while Cytotoxicity decreased from 46.9% to 39.4%.
- **PD:** Cytotoxicity increased from 46.5% to 64.6%, while Terminal Exhaustion decreased from 15.3% to 4.4%.

These observations highlight differences in the distribution of inferred T-cell functional states across response groups. They should be interpreted as descriptive patterns rather than evidence of treatment causality or independent clinical predictive ability.

### 6. Comparative functional-state analysis

An alluvial plot was generated to visualise the correspondence between functional-state assignments from TCellSI, StarCAT, and ProjecTILs.

This comparison provides a view of how different computational frameworks represent T-cell functional heterogeneity.

![Comparative alluvial plot](figures/alluvial_plots/benchmarked_alluvial_plot.png)

The visualisation represents a comparison of state assignments and should not be interpreted as a quantitative assessment of model accuracy or superiority.

## Key Findings

- Cytotoxicity was the predominant inferred functional state, accounting for 58.34% of the analysed T cells.
- Senescence represented the second-largest functional-state population, accounting for 23.34%.
- The overall T-cell population showed a higher proportion of CD8+ cells than CD4+ cells.
- Pre-treatment and post-treatment comparisons revealed differences in the relative distribution of inferred functional states.
- Clinical response groups exhibited distinct descriptive patterns in their functional-state compositions.
- Marker-gene expression analysis provided an additional layer for examining the transcriptional characteristics of the inferred states.
- Comparative visualisation highlighted differences in how computational frameworks represent T-cell functional states.

## Technologies and Tools

| Tool / Framework | Application |
|---|---|
| R | Data processing and computational analysis |
| Seurat | Single-cell RNA-seq preprocessing, clustering, and dimensionality reduction |
| TCellSI | T-cell functional-state scoring |
| StarCAT | Comparative T-cell gene-expression programme framework |
| ProjecTILs | Reference-atlas-based T-cell state annotation |
| UMAP | Single-cell dimensionality reduction and visualisation |
| Gene-expression analysis | Functional-state marker assessment |
| Data visualisation | Distribution plots, dot plots, UMAPs, and alluvial plots |

## Research Significance

This project demonstrates an application of computational immunology and single-cell transcriptomic analysis to investigate T-cell functional heterogeneity in CLL.

By integrating Seurat-based single-cell analysis with TCellSI functional-state scoring, the workflow provides a structured approach to examining T-cell populations across treatment conditions and clinical response groups.

The analysis also highlights the value of functional-state annotation as a complementary perspective to conventional cell-type identification, particularly when investigating treatment-associated changes in the immune microenvironment.

## Limitations and Future Scope

The findings should be interpreted within the scope of the available dataset and computational methodology.

- The analysis is based on a single publicly available cohort.
- Functional states are computationally inferred from gene-expression profiles rather than experimentally validated.
- Assigning each cell to its highest-scoring state simplifies potentially overlapping functional programmes.
- Helper and Regulating assignments were represented by very small cell populations in this dataset and require cautious interpretation.
- The observed treatment-associated differences do not establish causality.
- Larger independent cohorts and additional experimental validation would be valuable for assessing the reproducibility and biological significance of the observed patterns.

Future work could incorporate additional CLL cohorts, broader marker panels, complementary functional-state frameworks, and validation using independent datasets.

## Acknowledgement

This project was undertaken as part of a research internship at the **CSIR–Institute of Genomics and Integrative Biology (CSIR-IGIB), New Delhi**, under the guidance of **Dr. Sherry Bhalla**.

The work provided an opportunity to explore computational immunology, single-cell transcriptomics, and functional-state analysis in the context of haematological malignancies.

## References

1. Yang, J.-M., Zhang, N., Luo, T., Yang, M., Shen, W.-K., Tan, Z.-L., Xia, Y., Zhang, L., Zhou, X., Lei, Q., & Guo, A.-Y. (2024). TCellSI: A novel method for T cell state assessment and its applications in immune environment prediction. *iMeta, 3*(5), e231. https://doi.org/10.1002/imt2.231

2. Rendeiro, A. F., Krausgruber, T., Fortelny, N., et al. (2020). Chromatin mapping and single-cell immune profiling define the temporal dynamics of ibrutinib response in CLL. *Nature Communications, 11*, 577. https://doi.org/10.1038/s41467-019-14081-6

3. Hao, Y., Hao, S., Andersen-Nissen, E., Mauck, W. M., III, Zheng, S., Butler, A., et al. (2021). Integrated analysis of multimodal single-cell data. *Cell, 184*(13), 3573–3587.e29. https://doi.org/10.1016/j.cell.2021.04.048

4. Edgar, R., Domrachev, M., & Lash, A. E. (2002). Gene Expression Omnibus: NCBI gene expression and hybridization array data repository. *Nucleic Acids Research, 30*(1), 207–210. https://doi.org/10.1093/nar/30.1.207

5. Kotliar, D., Curtis, M., Agnew, R., Weinand, K., Nathan, A., Baglaenko, Y., et al. (2025). Reproducible single-cell annotation of programs underlying T cell subsets, activation states and functions. *Nature Methods, 22*, 1964–1980. https://doi.org/10.1038/s41592-025-02793-1

6. Andreatta, M., Corria-Osorio, J., Müller, S., Cubas, R., Coukos, G., & Carmona, S. J. (2021). Interpretation of T cell states from single-cell transcriptomics data using reference atlases. *Nature Communications, 12*, 2965. https://doi.org/10.1038/s41467-021-23324-4

---

*This repository documents the computational workflow, visualisations, and descriptive findings of the project. It is intended for research and educational purposes.*
