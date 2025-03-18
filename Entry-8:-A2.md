**Objective**  
Completing Assignment 2.

**Estimated Duration**  
- 20 hours

**Actual Duration**  
- **Work Time**: ~20 hours (including untracked time)

Project Time Tracker
<img width="1494" alt="image" src="https://github.com/user-attachments/assets/f9088fab-676b-4d07-8261-b6ad0172e147" />

# Project Summary

## Dataset Overview
This project continues the analysis from Assignment 1, using RNA-seq data from the Diet-omics Study of Urban and Rural Crohn Disease Evolution (SOURCE) cohort, available under GEO accession ID GSE233900. The dataset comprises 40 ileal tissue biopsy samples (20 Crohn’s disease patients and 20 non-CD controls). Raw RNA-seq counts were filtered, mapped to HUGO symbols using biomaRt, and normalized via the Trimmed Mean of M-values (TMM) method.

## Preprocessing Steps
- Genes with extremely low expression (<1 CPM in at least 4 samples) were removed.
- Mapped genes to HUGO symbols and removed transcripts lacking valid symbols or duplicates.
- The final dataset consists of 16,408 genes across 40 samples.
- Processed data stored in `A1_normalized_counts.RData` and `A1_truncated_sample_annotations.RData`.

## Exploratory Data Analysis
- Multi-Dimensional Scaling (MDS) plot shows a clear separation between Crohn’s disease and control samples.
- Normalized count data and sample metadata verified for consistency.

## Differential Expression Analysis
- Used `edgeR` to fit a quasi-likelihood negative binomial GLM for DE analysis.
- Out of 16,408 genes:
  - 8,151 genes exhibited nominal significance (p < 0.05).
  - 766 genes met a stricter log-fold change threshold of |logFC| > 1.
  - 6,886 genes remained significant after Benjamini-Hochberg FDR correction (FDR < 0.05).
- Volcano plot analysis highlighted the top 10 most statistically significant genes, including CXCL8, CXCR2, and FCGR3B.

## Heatmap Analysis
- Hierarchical clustering confirmed distinct expression patterns between CD and control groups.
- Differentially expressed genes grouped based on expression similarity.

## Over-Representation Analysis (ORA)
- Used `gprofiler2` to identify enriched pathways in upregulated, downregulated, and all significant genes.
- Key findings:
  - **Upregulated Pathways:** TNF signaling, IL-17 signaling, TLR signaling, Phagosome, Inflammatory Bowel Disease pathway.
  - **Downregulated Pathways:** Metabolic pathways, Vitamin digestion, Bile secretion, Fat digestion.
  - **Overlap:** Consistent enrichment in immune-related pathways for upregulated genes and metabolic suppression for downregulated genes.

## Comparison with Source Study
- Despite different analytical pipelines, there is a strong overlap in key pathways identified.
- Upregulated immune-related pathways align with the SOURCE study’s “Up in Crohn” gene modules.
- Downregulated metabolic processes correspond with the study’s findings on suppressed energy metabolism in CD patients.

## Conclusion
- The findings confirm transcriptomic alterations in Crohn’s disease, with significant upregulation of immune-related genes and suppression of metabolic pathways.
- These results validate the dataset’s robustness and its capacity to reflect Crohn’s disease-associated transcriptional changes.
- Future work may involve pathway-level integration with metabolomics and microbiome data.


#Additional Work
<img width="1102" alt="image" src="https://github.com/user-attachments/assets/2b0f1998-39f4-4671-955e-68c87e50467d" />
I checked that the output of the web based version of gprofiler was consistent with the R package output. 

# Lecture 7 Notes

### Overall
For RNA-seq: Use edgeR or similar (DESeq2)—methods specifically designed around negative binomial models.
For Microarray: Limma remains the gold standard.
Heatmap Visualization: Recommends ComplexHeatmap for flexibility.
Annotation:
    Stay up-to-date—outdated references risk omitting key gene lists.
    Leverage GMT files to easily load custom gene sets.
    Use standard, well-documented sources (e.g., GO, Reactome) or aggregator databases.

### DE Lecture
- More attributes improve model accuracy by reducing confounding effects.
- But adding attributes increases the number of hypothesis tests, leading to more stringent multiple testing corrections.
- FDR correction (Benjamini-Hochberg) is commonly used in RNA-seq because it balances false positives and false negatives.
- If too many covariates are added with limited samples, overfitting may occur and reduce statistical power.
- When there are multiple comparisons being done, we will need to correct the data (e.g., p value). Benjamin hochberg Dr.Isserlin prefers.

### Heat Map Lecture
    Preferred Package: ComplexHeatmap
        Praises its extensive customization, multiple annotation tracks, and robust documentation.
        Allows easily adding row/column annotations (e.g., tumor type, BRCA status, patient ID).
        Supports advanced features (e.g., dividing heatmaps into sections, controlling dendrograms, multi-layer annotations).

    Other Mentioned Options
        pheatmap: Was used in the past; simpler, but less flexible.
        Base R heatmap(): Basic functionality but limited advanced configuration compared to ComplexHeatmap.

Key Rationale:
ComplexHeatmap can handle virtually all cluster visualization needs in one package with minimal custom code.

## Annotation Sources Lecture
Annotation Sources & Databases

    Gene Ontology (GO) and Pathway Databases
        Emphasizes the importance of up-to-date annotations—many older tools or static datasets (e.g., certain versions of DAVID) can be out-of-date.
        Recommends combining multiple sources: GO terms, Reactome, KEGG, WikiPathways, and others (potentially aggregated via Pathway Commons or GeneCards).

    Using GMT Files
        Prefers the GMT file format (Gene Matrix Transposed) for gene sets/pathway definitions because it is widely recognized by GSEA and other tools.
        Advises students to generate or download recent GMT files to ensure current identifiers and newly discovered gene-function mappings are included.

    Curation & Updating
        Reiterates the importance of regularly updated resources—“If you’re using an old annotation, you’ll miss newly discovered genes and pathways.”
        Encourages checking whether annotation sets are curated by primary publications, large consortia, or inferred by electronic annotation (the latter may be less reliable).
