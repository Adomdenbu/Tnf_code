# Code for Visualization and Bioinformatics Analysis

This repository contains the R code and datasets required to reproduce the bioinformatics results and figures in the manuscript.

## 1. System Requirements

### Operating Systems

This code has been tested on: \* Windows 10 / 11

### Software Dependencies

The code is written in **R** (tested on R version 4.6). The following R packages are required, along with their dependencies: \* **CRAN Packages**: `tidyverse`, `ggplot2`, `ggrepel`, `clustree`, `cowplot`, `data.table`, `export`, `patchwork`, `dplyr`, `ggsci`, `Cairo`, `writexl` \* **Bioconductor Packages**: `clusterProfiler`, `monocle` \* **GitHub Packages**: `ggunchull`, `tidydr`

### Non-standard Hardware

- No non-standard hardware is required. However, because this project involves single-cell data processing and visualization, a computer with **at least 16GB of RAM** is highly recommended.

## 2. Installation Guide

### Installation Instructions

1.  Download and install R and RStudio from their official websites.
2.  Open RStudio and run the following code in the console to install the required packages:

``` r
# Install CRAN packages
install.packages(c("tidyverse", "ggplot2", "ggrepel", "clustree", "cowplot", 
                   "data.table", "export", "patchwork", "dplyr", "ggsci", "Cairo", "writexl"))

# Install Bioconductor packages
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("clusterProfiler", "monocle"))

# Install GitHub packages
if (!require("devtools", quietly = TRUE))
    install.packages("devtools")
devtools::install_github("xiayh17/ggunchull")
devtools::install_github("YuLab-SMU/tidydr")
```

### Installation InstructionsTypical Install Time

Installing all dependencies on a "normal" desktop computer with a stable internet connection typically takes 5 to 10 minutes.

## 3. Demo

### Instructions to run on data

1.  Open `R code for visualization.Rmd` in RStudio.
2.  Set your working directory to this repository folder.
3.  The demo dataset is provided in the `object/sgNTC` directory.
4.  Knit the Rmd file or run the code chunks sequentially to generate the plots.

### Expected Output

Running the demo code will generate various bioinformatics plots (e.g., UMAP/tSNE, dot plots, cluster trees) and output data tables in the working directory.

### Expected Run Time

Running the complete demo script on a "normal" desktop computer takes approximately **3 to 5 minutes**.

## 4. Instructions for Use

### How to run the software on your data

To apply this code to your own data: 1. Replace the data files in the `object/` directory with your own processed Seurat objects or matrices. 2. Modify the input file paths and variable names in `R code for visualization.Rmd` to match your dataset. 3. Run the code chunks as needed.
