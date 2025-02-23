**Objective**  
Completing Assignment 1.

**Estimated Duration**  
- 20 hours

**Actual Duration**  
- **Work Time**: 30 hours

**Procedure**

# Dataset Decision
Deciding on a dataset is in the previous entry, entry 5. I initially chose the dataset GSE215924 thinking that the proposed pipeline for A1 would be functional despite not having raw count data. In the end, I had to switch my dataset to GSE233900.

Here is the introduction and a graphic from the original dataset. More can be found in the first commit of my A1 noted initial submission.

## Previous Dataset Introduction and Graphic

Crohn’s disease (CD) is a chronic inflammatory bowel disease (IBD) that affects the gastrointestinal tract, often leading to severe complications such as strictures, fistulas, and malabsorption [@kugathasan_2017a]. While the exact cause remains unknown, CD is believed to result from a combination of genetic susceptibility, immune dysregulation, and environmental triggers [@kugathasan_2017a]. Current treatments, including biologics such as anti-tumor necrosis factor (TNF) agents, help manage symptoms but are not universally effective, with many patients failing to respond or developing resistance over time [@kugathasan_2017a; @nwokafor_2019].

After some deliberation, I sought to analyze a transcriptomic dataset related to Crohn’s disease, specifically focusing on gene expression differences in nonlesional ileal tissue from CD patients. I searched the GEO database using the keyword "Crohn's disease", while applying filters for bulk RNA sequencing and "Homo sapiens" to ensure the dataset was both bulk RNA-seq and human-derived. The exact query I used is noted here: (Homo sapiens[Organism]) AND (RNA-seq[Title] OR bulk RNA-seq[Title]) AND (Crohn[Title] OR crohn[Title]).

The dataset I identified, GSE215924, is a dataset from a study investigating transcriptomic alterations in the uninflamed ileum of Crohn’s disease (CD) patients compared to non-CD controls [@lee_2025]. This dataset intrigued me because, despite appearing histologically normal, nonlesional intestinal tissue in CD may still exhibit gene expression changes indicative of immune dysregulation and early disease processes [@lee_2025]. As someone with IBD, my personal interest is to discover more about IBD through the analysis of this data set.

The dataset comprises 79 total samples: 70 from Crohn’s disease patients and 9 from non-CD controls (patients with right colon cancer, colorectal cancer that occurs in the right side of the colon). Right colon cancer controls have been used in past studies when examining ileal transcriptomes in Crohn’s disease and IBD. This is because ileal tissue from cancer patients tends to be histologically normal, meaning it can serve as a "healthy" control.

RNA-seq was performed on macroscopically uninflamed ileal tissue resected from these individuals. For this report, I will focus on a subset of samples, comparing CD patients with non-CD controls to assess differentially expressed genes (DEGs).

<img width="758" alt="image" src="https://github.com/user-attachments/assets/ed70a3c5-e267-4092-b208-95f5992ba3fa" />

# GSE233900 Analysis Ovewview and Pipeline Association

## Data Preprocessing  

- **Data Download:** Used `GEOquery` to retrieve metadata and expression counts.  
- **Quality Assessment:** Plotted library size distributions, density plots, and boxplots to check for technical artifacts.  
- **Filtering:** Removed lowly expressed genes (genes with <1 CPM in ≥4 samples) to reduce noise, reducing gene count from 39,376 → 19,118.  
- **Normalization:** Applied TMM normalization using `edgeR` to correct for sequencing depth differences.  
- **Sample Clustering:** Generated MDS plots showing clear separation between CD and control groups, supporting downstream differential expression analysis.  

## Mapping to HUGO Gene Symbols  

- Used `biomaRt` to convert Entrez Gene IDs to HUGO symbols.  
- Removed 2,363 genes that could not be mapped to HUGO symbols.  
- Handled 95 duplicate genes by summing expression counts across transcript variants, resulting in 16,408 unique genes.  

## Connection to the Bioinformatics Pipeline  

1. **Extract Gene List from Omics Experiment**  
   - Retrieved raw RNA-seq counts, performed quality control, and normalized expression values.  

2. **Perform Pathway Enrichment Analysis** (Next Step)  
   - The HUGO-mapped, normalized dataset is now ready for pathway analysis (e.g., GO, KEGG, Reactome) to identify key biological pathways in CD.  
3. **Visualize**  
   - Generated boxplots, density plots, MDS plots, and BCV plots to confirm data quality and sample clustering.  

4. **Interpret**  
   - The distinct clustering of CD vs. control samples in MDS plots suggests that diet and microbiome-linked pathways may be differentially regulated in CD. 

Note that steps 3 and 4 are extensions to later assignments, I presume step 2 is the gateway to assignment 2.

