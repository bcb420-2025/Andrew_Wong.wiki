**Objective**  
Completing Assignment 2.

**Estimated Duration**  
- 20 hours

**Actual Duration**  
- **Work Time**: 17 hours (closer to 22 hours including reading papers).

Project Time Tracker
<img width="1494" alt="image" src="https://github.com/user-attachments/assets/f9088fab-676b-4d07-8261-b6ad0172e147" />

**Procedure**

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
