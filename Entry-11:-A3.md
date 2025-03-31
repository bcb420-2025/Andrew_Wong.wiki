**Objective**  
Deepen the transcriptomic analysis by integrating functional enrichment and network visualization to uncover novel insights into Crohn’s disease mechanisms.

**Estimated Duration**  
- 25 hours

**Actual Duration**  
- Work Time: ~22 hours (including data troubleshooting and network refinement)

Project Time Tracker  
<img width="1494" alt="Project Time Tracker" src="https://github.com/user-attachments/assets/sample_image_assignment3.png" />

# Project Summary

## Dataset and Preprocessing Overview
This analysis continues from the previous assignments using RNA-seq data from GEO accession GSE233900. The dataset comprises 40 ileal biopsy samples (20 from Crohn’s disease patients and 20 from healthy controls) that were filtered, normalized via the TMM method, and mapped to HGNC symbols. Preprocessing quality checks confirmed that the dataset is robust for downstream analyses.

## Functional Enrichment Analysis
Building on the differential expression results from Assignment 2, the focus in Assignment 3 is on a comprehensive functional enrichment assessment:
- **GSEA (Gene Set Enrichment Analysis):** A ranked list based on log-fold changes and p-values was created to run GSEA in preranked mode. This approach captures pathway-level trends by considering all genes rather than only those above a fixed threshold.
- **ORA (Over-Representation Analysis):** Differentially expressed genes (FDR < 0.05) were also analyzed using ORA. The results reaffirmed the upregulation of key inflammatory pathways and the downregulation of metabolic pathways.

## Network Visualization and Dark Matter Analysis
Cytoscape was employed to build an enrichment map from the GSEA output:
- **Enrichment Map:** Nodes representing enriched gene sets were clustered with AutoAnnotate to reveal functional modules, such as TNF, IL-17, and Toll-like receptor signaling clusters.
- **Dark Matter Genes:** Genes identified as significantly differentially expressed but not present in any enriched gene set were examined as “dark matter.” This analysis may highlight novel regulatory elements or previously unrecognized pathways.

## Key Findings and Interpretation
- **Immune Activation:** Robust enrichment of pro-inflammatory pathways (e.g., TNF, IL-17, TLR signaling) supports their central role in Crohn’s disease pathology.
- **Metabolic Suppression:** Downregulation of pathways involved in lipid metabolism, vitamin absorption, and bile secretion was confirmed, consistent with clinical observations.
- **Network Clustering:** The enrichment map revealed interconnected clusters, emphasizing that immune dysregulation in Crohn’s is a coordinated process.
- **Novel Insights:** The dark matter gene analysis uncovered several differentially expressed genes that do not map to known pathways, suggesting potential targets for future investigation.

## Comparative Analysis with Previous Assignments
Assignment 3 extends the binary threshold analysis from Assignment 2 by:
- Utilizing non-thresholded GSEA to detect subtle but biologically relevant pathway enrichments.
- Integrating network visualization to better contextualize the relationships among pathways.
- Revealing “dark matter” genes that may indicate novel regulatory mechanisms beyond traditional pathway annotations.

## Conclusion
The advanced analysis in Assignment 3 reinforces the role of immune dysregulation and metabolic alterations in Crohn’s disease. The integration of GSEA, ORA, and network visualization has provided a more nuanced view of the underlying biology, while the identification of dark matter genes opens avenues for further research. Future work will focus on integrating these findings with additional omics data to explore their clinical relevance.

# Additional Work
<img width="1102" alt="Additional Analysis" src="https://github.com/user-attachments/assets/sample_image_assignment3_additional.png" />
I cross-validated the network clusters with current literature and refined the dark matter gene list to prioritize candidates for follow-up work.

Additionally, I spent a good amount of time trying to trouble shoot Cytoscape which seemed to be having issues with deletion.

# Lecture 8 Notes

### Functional Enrichment Techniques
- **GSEA vs. ORA:**  
  GSEA analyzes the entire ranked gene list to capture subtle pathway enrichments, while ORA focuses on a predefined set of significant genes. This complementary approach ensures robust pathway detection.
- **Network Analysis:**  
  Cytoscape’s enrichment map, enhanced by AutoAnnotate, allowed for the visualization of functionally related clusters, highlighting the interconnected nature of immune responses in Crohn’s disease.

### Practical Considerations
- Verify the consistency of enrichment results across methods.
- Use network visualization tools to simplify node relationships.
- Explore dark matter genes as they may reveal novel aspects of disease biology not captured by standard annotations.

# References
1. Chen, X., et al. (2022). Role of the proteasome in immune regulation. *Journal of Inflammation*.
2. Lu, Y. (2018). Toll-like receptor signaling in intestinal inflammation. *Gut Microbes*.
3. Subramanian, A., et al. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. *PNAS*.
