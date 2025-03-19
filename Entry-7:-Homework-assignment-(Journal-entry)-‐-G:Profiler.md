**Objective**  
Completing Assignment g:profiler Assignment.

**Estimated Duration**  
- 1 hours

**Actual Duration**  
- **Work Time**: 2 hours (1 hours to write the journal entry)

# Answers
## 1. Top Term Returned in Each Data Source (Initial g:Profiler Run)
- GO:BP: Immune response (GO:0006955)  
- Reactome (REAC): Immune System (R‐HSA‐168256)  
- WikiPathways (WP): TYROBP Causal Network (WP3945)  

## 2. Number of Genes in Each of the Above Genesets Returned
- GO:BP (Immune response):
  - Genes in term (T) = 2,294
  - Genes in query (Q) = (total query size)
  - Genes in query overlapping term (T ∩ Q) = 424
  - Total genes in background (U) = 17,906  

- Reactome (Immune System):
  - Genes in term (T) = 2,147
  - Genes in query (Q) = (total query size)
  - Genes in query overlapping term (T ∩ Q) = 324
  - Total genes in background (U) = 10,594  

- WikiPathways (TYROBP Causal Network):
  - Genes in term (T) = 61
  - Genes in query (Q) = (total query size)
  - Genes in query overlapping term (T ∩ Q) = 260
  - Total genes in background (U) = 6,646  

## 3. Number of Genes from the Query Found in the Above Genesets
- GO:BP (Immune response): 424 genes from the query  
- Reactome (Immune System): 324 genes from the query  
- WikiPathways (TYROBP Causal Network): 260 genes from the query  

## 4. Changes in Results After Limiting Geneset Size (5–200 Genes)
After adjusting the g:Profiler settings to limit geneset size to between 5 and 200 genes, the results changed as follows:
- GO:BP: The top term changed to *response to interferon-gamma* (GO:0034341)  
- Reactome: The top term changed to *Immunoregulatory interactions between a Lymphoid and a non‐Lymphoid cell* (R‐HSA‐198933)  
- WikiPathways: The top term remained the same (TYROBP Causal Network, WP3945)  

## 5. Ovarian Cancer Expression Subtype Representation
The data most closely matches the Immunoreactive subtype of ovarian cancer. This subtype is characterized by upregulation of immune-related genes, which aligns with the strong enrichment of immune-response pathways identified in the analysis.

## 6. Bonus: Presence of TFEC (ENSG00000105967) in Enriched Pathways
TFEC is present in the enriched terms identified by g:Profiler for this query. It is typically associated with:
- Immune response (GO:0006955)
- Regulation of transcription (GO:0006355 and related GO terms)
- Macrophage and osteoclast differentiation pathways (depending on annotation updates)
