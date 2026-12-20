# 🧬 RNA-seq Differential Gene Expression Analysis
## Obesity vs. Normal Weight in The Simpsons

📄 **Full analysis report:** [`Actividad2_Grupo4.Rmd`](Actividad2_Grupo4.Rmd) (code) · [`Actividad2_Grupo4.html`](Actividad2_Grupo4.html) (rendered report, download to view)

### 📌 Project Overview

This project presents a differential gene expression analysis using simulated RNA-seq data to investigate genes potentially associated with obesity.

The study compares two experimental groups represented by characters from The Simpsons:

- **Obese group (Obeso1, n = 2):** Homer Simpson and Abraham Simpson.
- **Normal-weight group (n = 3):** Bart Simpson, Lisa Simpson and Maggie Simpson.

The analysis was conducted as part of a Bioinformatics Master's degree assignment (UNIR).

**Note:** This is a fictional dataset developed for educational purposes. The results should not be interpreted as real clinical or biological evidence.

### 🎯 Objectives

1. Assess the quality of simulated RNA-seq sequencing data.
2. Process and quantify RNA-seq reads.
3. Identify differentially expressed genes between obese and normal-weight individuals.
4. Visualize gene expression patterns.
5. Explore the biological functions of genes potentially associated with obesity.

## 📁 Repository Structure

| Folder / file | Content |
|---|---|
| `Quality Control/` | FastQC and MultiQC |
| `Paired-End Read Synchronization/` | Read repair with BBTools |
| `Salmon Quantification/` | Transcript quantification with Salmon |
| `Count Matrix/` | Gene-level count matrix with tximport |
| `Differential Gene Expression/` | DESeq2, edgeR and their comparison |
| `Data Visualization/` | Volcano plot, log2FC, PCA, heatmap, Reactome and GO |
| `Actividad2_Grupo4.Rmd` / `.html` | Complete analysis in a single report |

## 🛠️ Bioinformatics Tools

| Tool | Purpose |
|------|---------|
| FastQC / MultiQC | Quality control of sequencing reads |
| BBTools (repair.sh) | Synchronization of paired-end reads |
| Salmon | Transcript abundance quantification |
| tximport | Transcript-to-gene summarization |
| DESeq2 | Differential gene expression analysis |
| edgeR | Validation of differential expression |
| ggplot2 / pheatmap | Data visualization |
| ReactomePA / clusterProfiler | Pathway and Gene Ontology enrichment |

## 🔬 Methodology

1. **Quality control:** FastQC and MultiQC (per-base quality, adapter content).
2. **Read processing:** paired-end reads synchronized with BBTools.
3. **Quantification:** Salmon (selective alignment against the reference transcriptome).
4. **Gene-level counts:** tximport sums transcript counts per gene.
5. **Differential expression:** DESeq2 (padj < 0.05), confirmed with edgeR.
6. **Functional analysis:** Reactome pathways and GO Biological Process.

## 📊 Main Results

- **9 differentially expressed genes**, identical in DESeq2 and edgeR.
- **Up in obese group:** LEPR, POMC, PCSK1, SH2B1.
- **Down in obese group:** MC4R, LEP, BDNF, NTRK2, CADM2.
- Enriched pathways: *Signaling by Leptin*, peptide hormone metabolism, NTRK2 signaling; GO: feeding behavior, response to leptin.
- **Interpretation:** the leptin–melanocortin pathway seems upregulated upstream (LEPR, POMC) but blocked at MC4R, which would reduce satiety.
- **Limitation:** small sample size and age confounded with group (obese = adults, normal weight = children).

## 👩‍🔬 Authors

- María Alfonso Triguero
- María Arce Guerrero
- Lucía Díaz Pulido
- Laura Naranjo Lérida
- Maddi Vitoria Odriozola

Group 4 · Máster Universitario en Bioinformática (UNIR) · *Secuenciación y Ómicas de Próxima Generación*
