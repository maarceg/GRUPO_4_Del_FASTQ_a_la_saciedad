# 🧬 RNA-seq Differential Gene Expression Analysis
## Obesity vs. Normal Weight in The Simpsons
## Repository Structure

### 📌 Project Overview

This project presents a differential gene expression analysis
using simulated RNA-seq data to investigate genes potentially
associated with obesity.

The study compares two experimental groups represented by
characters from The Simpsons:

- **Obese group:** Homer Simpson and Abraham Simpson.
- **Normal-weight group:** Bart Simpson, Lisa Simpson
  and Maggie Simpson.

The analysis was conducted as part of a Bioinformatics
Master's degree assignment.

### 🎯 Objectives

The main objectives of this project are:

1. Assess the quality of simulated RNA-seq sequencing data.
2. Process and quantify RNA-seq reads.
3. Identify differentially expressed genes between
   obese and normal-weight individuals.
4. Visualize gene expression patterns.
5. Explore the biological functions of genes potentially
   associated with obesity.

### 🧪 Experimental Design

The dataset contains simulated RNA-seq samples representing
characters from The Simpsons.

The differential expression analysis focuses on:

- **Obese (n = 2):** Homer and Abraham Simpson.
- **Normal weight (n = 3):** Bart, Lisa and Maggie Simpson.

**Note:** This is a fictional dataset developed for
educational purposes. The results should not be interpreted
as real clinical or biological evidence.

## 🛠️ Bioinformatics Tools

The analysis was performed using the following tools:

| Tool | Purpose |
|------|---------|
| FastQC | Quality control of sequencing reads |
| MultiQC | Aggregation of quality control reports |
| BBTools | Synchronization and repair of paired-end reads |
| Salmon | Transcript abundance quantification |
| R | Statistical analysis and data visualization |
| DESeq2 | Differential gene expression analysis |
| ggplot2 | Visualization of gene expression results |
| pheatmap | Gene expression heatmaps |
| clusterProfiler | Functional enrichment analysis |
| ReactomePA | Biological pathway enrichment analysis |

---

## 🔬 Methodology

The RNA-seq analysis followed these main steps:

### 1. Quality Control

Sequencing quality was assessed using FastQC and MultiQC.

The analysis evaluated:
- Per-base sequence quality.
- Adapter contamination.
- Sequencing read quality.

### 2. Read Processing

Paired-end sequencing reads were synchronized using
BBTools to ensure correct correspondence between
forward and reverse reads.

### 3. Transcript Quantification

Salmon was used to estimate transcript abundance
from the simulated RNA-seq reads.

### 4. Differential Gene Expression Analysis

Differential expression analysis was performed using
DESeq2 in R.

The comparison included:
- Obese group (n = 2).
- Normal-weight group (n = 3).

### 5. Data Visualization

Gene expression patterns were explored using
visualization techniques such as:

- Principal Component Analysis (PCA).
- Heatmaps.
- Differential expression plots.
