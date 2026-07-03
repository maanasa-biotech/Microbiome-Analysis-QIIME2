# Microbiome-Analysis-QIIME2
Comparative analysis of the vaginal microbiome of cattle and horses using QIIME2.

---

## Project Overview

This project presents a comparative analysis of the vaginal microbiomes of cattle (*Bos taurus*) and horses (*Equus caballus*) using publicly available 16S rRNA gene sequencing data obtained from the NCBI Sequence Read Archive (SRA). The sequencing data were analyzed using QIIME2 to investigate microbial diversity, taxonomic composition, and community structure.

---

## Objectives

- Compare the vaginal microbiome composition of cattle and horses.
- Evaluate alpha and beta diversity.
- Identify dominant bacterial taxa.
- Visualize microbial community structure.
- Perform statistical analysis of microbial diversity.

---

## Data Source

The datasets analyzed in this repository were obtained from the **NCBI Sequence Read Archive (SRA)**.

| Species | BioProject | Original Study |
|----------|------------|----------------|
| *Bos taurus* | PRJNA629084 | Quereda et al., 2020 |
| *Equus caballus* | PRJNA629105 | Barba et al., 2020 |

This project is a secondary bioinformatics analysis of publicly available 16S rRNA gene sequencing datasets. No experimental sample collection, DNA extraction, library preparation, or sequencing was performed as part of this work. The repository focuses on the downstream analysis of the sequencing data using QIIME2 and R.

**Note:** No experimental sample collection or sequencing was performed in this study. This project focuses on downstream bioinformatics analysis of publicly available sequencing data.

 
---

## Bioinformatics Workflow

1. Retrieval of raw sequencing data from NCBI SRA
2. Conversion of SRA files to FASTQ format
3. Import of sequencing data into QIIME2
4. Quality assessment of sequencing reads
5. Denoising using DADA2
6. Generation of Amplicon Sequence Variants (ASVs)
7. Taxonomic classification
8. Alpha diversity analysis
9. Beta diversity analysis
10. Taxonomic composition analysis
11. Statistical analysis
12. Data visualization using R

## Software Used

- QIIME2
- R
- phyloseq
- vegan
- ggplot2
- qiime2R

---

## Repository Structure

```
Microbiome-Analysis-QIIME2
│
├── README.md
├── data/
├── scripts/
├── results/
├── figures/
└── docs/
```

---

## Analysis Performed

### Quality Control

- Sequence quality visualization
- Read filtering
- Chimera removal
- Denoising using DADA2

### Taxonomic Analysis

- Taxonomic assignment
- Relative abundance analysis
- Taxonomic bar plots

### Alpha Diversity

- Shannon Diversity
- Simpson Diversity
- Chao1 Richness
- Observed Features

### Beta Diversity

- Bray-Curtis Distance
- Jaccard Distance
- PCoA
- PERMANOVA

### Data Visualization

- Taxonomic Bar Plots
- Alpha Diversity plots
- PCoA Plots
- Heatmaps

---

## Skills Demonstrated

- Microbiome Bioinformatics
- QIIME2 Workflow
- 16S rRNA Analysis
- R Programming
- Statistical Analysis
- Data Visualization
- Reproducible Research
- Biological Data Interpretation

---

## reference
- Barba, M., Martínez-Boví, R., Quereda, J. J., Mocé, M. L., Plaza-Dávila, M., Jiménez-Trigos, E., Gómez-Martín, Á., González-Torres, P., Carbonetto, B., & García-Roselló, E. (2020). Vaginal Microbiota Is Stable throughout the Estrous Cycle in Arabian Mares. Animals, 10(11), 2020. https://doi.org/10.3390/ani10112020
- Quereda, J. J., Barba, M., Mocé, M. L., Gomis, J., Jiménez-Trigos, E., García-Muñoz, Á., Gómez-Martín, Á., González-Torres, P., Carbonetto, B., & García-Roselló, E. (2020). Vaginal Microbiota Changes During Estrous Cycle in Dairy Heifers. Frontiers in Veterinary Science, 7, 371. https://doi.org/10.3389/fvets.2020.00371

--- 

## Author

**Maanasa E**

Integrated M.Sc. Biotechnology Student

Research Interests:
- Bioinformatics
- Microbiome Research
- Next Generation Sequencing (NGS)
- Computational Biology
- Microbial Genomics

LinkedIn:
https://www.linkedin.com/in/maanasa-e-3b141037a/

GitHub:
https://github.com/maanasa-biotech

