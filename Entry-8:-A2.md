
## Lecture 7 Notes

### Overall
For RNA-seq: Use edgeR or similar (DESeq2)—methods specifically designed around negative binomial models.
For Microarray: Limma remains the gold standard.
Heatmap Visualization: The professor strongly recommends ComplexHeatmap for its power and flexibility.
Annotation:
    Stay up-to-date—outdated references risk omitting key biology.
    Leverage GMT files to easily load custom gene sets.
    Use standard, well-documented sources (e.g., GO, Reactome) or aggregator databases.

### DE Lecture
- More attributes improve model accuracy by reducing confounding effects.
- But adding attributes increases the number of hypothesis tests, leading to more stringent multiple testing corrections.
- FDR correction (Benjamini-Hochberg) is commonly used in RNA-seq because it balances false positives and false negatives.
- If too many covariates are added with limited samples, overfitting may occur and reduce statistical power.
- When there are multiple comparisons being done, we will need to correct the data (e.g., p value). Benjamin hochberg Dr.Isserlin prefers.


