# ΔyhbD RNA-seq Differential Expression Analysis

**Author:** Patrik Brück<br>
**Institution:** Philipps-Universität Marburg, Graumann Lab<br>
**Date:** February 2026

## Overview

This R Markdown pipeline performs differential gene expression analysis of *Bacillus subtilis* NCIB 3610 wild-type and Δ*yhbD* strains under control and vancomycin treatment conditions.

The analysis supports Velten et al. (2026), *Frontiers in Microbiology* ([doi:10.3389/fmicb.2026.1922879](https://doi.org/10.3389/fmicb.2026.1922879)). Raw sequencing data and processed count matrices are deposited at NCBI GEO under accession [GSE326318](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE326318).

## Experimental Design

- **Organism:** *Bacillus subtilis* NCIB 3610
- **Strains:** Wild-type and Δ*yhbD*
- **Treatment:** 4 µg/mL vancomycin for 60 min vs. untreated control
- **Replicates:** 3 biological replicates per condition (12 samples total)
- **Sequencing:** Paired-end 2×150 bp, Illumina NovaSeq X (Eurofins Genomics)

## Pipeline

Raw reads were aligned to the *B. subtilis* NCIB 3610 reference genome (GenBank CP020102.1) using STAR (v2.7.11a) and quantified with featureCounts (v2.1.1) via Galaxy Europe. Differential expression analysis was performed using DESeq2 (v1.44.0) with the design formula `~ cell_type * condition`. Log2 fold changes were shrunk using ashr. Genes were considered differentially expressed at adjusted p-value < 0.1 and |shrunk log2FC| > 1.

## Repository Contents

```
RNAseq-yhbD-analysis/
├── README.md
└── markdown_kristin2_featurecount.Rmd   # Full analysis pipeline
```

## Dependencies

All analyses were performed in R v4.4.1. Key packages:

| Package        | Version | Purpose                 |
|----------------|---------|-------------------------|
| DESeq2         | 1.44.0  | Differential expression |
| ashr           | 2.2.63  | LFC shrinkage           |
| ggplot2        |         | Visualization           |
| ComplexHeatmap |         | Heatmap figures         |
| patchwork      |         | Figure assembly         |
| ggrepel        |         | Label repulsion         |

### Install Bioconductor packages

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("DESeq2", "ashr", "ComplexHeatmap", "rtracklayer"))
```

### Install CRAN packages

```r
install.packages(c("ggplot2", "ggrepel", "ggrastr", "patchwork",
                   "tidyverse", "readxl", "openxlsx", "officer"))
```

## Usage

1. Clone this repository
2. Set the working directory to the folder containing the featureCounts `.tabular` files
3. Update `mydir` in the `settings` chunk to your local path
4. Run the chunks sequentially in RStudio

## Citation

If you use this pipeline, please cite:

- Velten K, Brück P, Alipour S, Meier D, Hochberg GKA, Klemm P, Lechner M, Becker A, Graumann PL (2026). DUF4004 protein BacR (YhbD) of *Bacillus subtilis* is a regulator of bactofilin expression and interacts with bactofilins in a switch-like manner. *Frontiers in Microbiology* 17:1922879. https://doi.org/10.3389/fmicb.2026.1922879
- Love MI, Huber W, Anders S (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology* 15:550.

## Data Availability

| Resource | Accession |
|----------|-----------|
| NCBI GEO (raw reads and count matrices) | [GSE326318](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE326318) |
| Publication | [doi:10.3389/fmicb.2026.1922879](https://doi.org/10.3389/fmicb.2026.1922879) |
| Reference genome | [CP020102.1](https://www.ncbi.nlm.nih.gov/nuccore/CP020102.1) |

## Contact

Patrik Brück, Philipps-Universität Marburg

For questions about the analysis pipeline, please open a GitHub issue.
