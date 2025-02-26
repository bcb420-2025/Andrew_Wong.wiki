### 7 - Annotation sources homework

# KEGG: Kyoto Encyclopedia of Genes and Genomes

## 1) What sort of data is it? What sort of information does it offer us?

The Kyoto Encyclopedia of Genes and Genomes (KEGG) integrates genomic, chemical, and systemic functional information to facilitate the understanding of high-level biological systems and their interactions.

KEGG offers a collection of databases that provide information on genes, proteins, metabolic pathways, diseases, drugs, and chemical substances. For human genes, KEGG supplies annotations that include:

- Pathway Information: KEGG PATHWAY contains manually curated pathway maps representing molecular interaction and reaction networks, such as metabolism, genetic information processing, environmental information processing, cellular processes, organismal systems, human diseases, and drug development.
- Functional Units: KEGG MODULE provides modules or functional units of genes, representing tighter functional units within a pathway map, such as subpathways conserved among specific organism groups and molecular complexes.
- Hierarchical Classifications: KEGG BRITE offers hierarchical classifications of biological entities, including genes, proteins, organisms, diseases, drugs, and chemical compounds, supplementing pathway information with various relationship types.
- Genomic Information: KEGG GENES and KEGG GENOME provide gene and protein-level information and organism-level information, respectively, for complete genomes, facilitating the linking of genomic information with systemic functions.
- Chemical Information: KEGG COMPOUND and KEGG REACTION contain information on chemical compounds and reactions, enabling the exploration of chemical structure transformation networks and their association with genes and proteins.

## 2) When and where was it published? Was it published?

KEGG was initiated in 1995 as part of the Japanese Human Genome Program. It has been described in several scientific publications, including:

- 1997: "KEGG: Kyoto Encyclopedia of Genes and Genomes" published in *Nucleic Acids Research*.
- 2000: "The KEGG databases at GenomeNet" published in *Nucleic Acids Research*.
- 2016: "KEGG as a reference resource for gene and protein annotation" published in *Nucleic Acids Research*.
- 2023: "KEGG: biological systems database as a model of the real world" published in *Nucleic Acids Research*.

## 3) Is this annotation set updated regularly or is it a static source?

KEGG is actively maintained. The database undergoes continuous enhancements to incorporate data, with release notes detailing feature updates.

## 4) Where can I find this data?

KEGG data is accessible through its official website: [KEGG Database](https://www.genome.jp/kegg/). Users can explore databases and download data files directly from the website.

## 5) How is the data formatted and released? Does it exist in some sort of standard file format?

KEGG data is available in multiple formats:

- KEGG Markup Language (KGML): An XML-based format representing KEGG pathway maps, facilitating computational analyses and data exchange.
- Tab-Delimited Text Files: For various datasets, including gene annotations and pathway information, enabling straightforward integration with other data analysis tools.
- FASTA Format: For nucleotide and protein sequences, supporting sequence analysis applications.

## 6) What identifiers are associated with these annotations?

- KEGG Orthology (KO) Numbers: Unique identifiers (e.g., K00001) assigned to ortholog groups, linking genes across different species based on functional equivalence.
- KEGG Gene IDs: Specific identifiers for genes within the KEGG GENES database, formatted as a combination of organism code and gene number (e.g., hsa:10458 for a human gene).
- Compound IDs (C Numbers): Identifiers for chemical compounds (e.g., C00031 for glucose).
- Reaction IDs (R Numbers): Identifiers for chemical reactions (e.g., R00200 for a specific enzymatic reaction).

These identifiers enable seamless cross-referencing within KEGG and integration with external databases.

---

## References

1. KEGG Database: [https://www.genome.jp/kegg/](https://www.genome.jp/kegg/)
2. KEGG Pathway Information: [https://www.genome.jp/kegg/pathway.html](https://www.genome.jp/kegg/pathway.html)
3. KEGG Publications:
   - Kanehisa, M., & Goto, S. (2000). "KEGG: Kyoto Encyclopedia of Genes and Genomes." *Nucleic Acids Research*, 28(1), 27-30. [DOI:10.1093/nar/28.1.27](https://academic.oup.com/nar/article/28/1/27/2384328)
   - Kanehisa, M., Furumichi, M., Sato, Y., Ishiguro-Watanabe, M., & Tanabe, M. (2023). "KEGG: biological systems database as a model of the real world." *Nucleic Acids Research*, 51(D1), D587-D592. [DOI:10.1093/nar/gkab1070](https://academic.oup.com/nar/article/51/D1/D587/6389068)
   - Kanehisa, M., Sato, Y., Kawashima, M., Furumichi, M., & Tanabe, M. (2016). "KEGG as a reference resource for gene and protein annotation." *Nucleic Acids Research*, 44(D1), D457-D462. [DOI:10.1093/nar/gkv1070](https://academic.oup.com/nar/article/44/D1/D457/2502600)

---
