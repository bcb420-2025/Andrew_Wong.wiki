# Searching on GEO DataSets
## Search Queries
- (Homo sapiens[Organism]) AND (RNA-seq[Title] OR bulk RNA-seq[Title]) AND (cancer[Title] OR tumor[Title]) 
- (Homo sapiens[Organism]) AND (RNA-seq[Title] OR bulk RNA-seq[Title]) AND (brain[Title] OR neurological[Title] OR Alzheimer[Title] OR Parkinson[Title] OR epilepsy[Title]) 
- 

## Candidates
https://www.ncbi.nlm.nih.gov/bioproject/1062803
- Feedback: complicated design and lots different conditions and time points. If you can sort through it all there should be data here to use but might be challenging.

https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE215924 
- https://pubmed.ncbi.nlm.nih.gov/39604213/
Found paper through googling. Includes H Lee and Y Lee as primary authors, accords with geo query.

Crohn's disease data, super interesting!

# Lecture 3: Finding a Suitable Dataset

## Course Overview
1. **Dataset Selection**: Each student must choose a unique -omics expression dataset.  
2. **Data Preprocessing**: Normalize and clean the dataset.  
3. **Differential Expression Analysis**: Identify significantly regulated genes or features.  
4. **Pathway & Network Analysis**: Visualize and interpret results via downstream biological analyses.

## Why Finding the Right Dataset Matters
- This is often the most challenging part because there's a vast amount of data available.
- It’s crucial to select something **recent**, **human**, and **RNA-Seq** based (to directly apply the methods taught).
- The dataset **must** be publicly accessible and provided in a format that can be processed via code (e.g., count data rather than raw sequencing files).

## Key Requirements
- **Human RNA-Seq data** (profiling by high-throughput sequencing).
- **Count data available** (not just raw FASTQ files) so can easily do downstream analyses without enormous computational overhead.
- **Accessible via reproducible means** (e.g., R packages or programmatic download), rather than manual download from ambiguous sources.
- **Adequate sample size** (enough replicates and/or conditions to conduct meaningful differential expression analysis).

## Recommended Data Sources

1. **GEO (Gene Expression Omnibus)**  
   - Largest resource of expression data (many dataset types).  
   - Use built-in filters to narrow searches (e.g., “High-throughput sequencing,” “Homo sapiens,” publication date range, presence of supplementary files in TXT format, etc.).
   - Check that datasets include a publication or at least enough metadata to understand the experiment.

2. **Recount2**  
   - An effort to reanalyze and uniformly process multiple GEO submissions.  
   - Has an R package for easier data retrieval and consistent processing.

3. **Genome Data Commons (GDC)**  
   - Major repository for cancer datasets (e.g., TCGA).  
   - Has an R package to access data.  
   - Pay attention if can find enough **matched controls** or the study design.

## Practical Tips for GEO Searches
- Use search terms relevant to topic (e.g., “ovarian cancer”) within the last few years.  
- Filter for:
  - **Species**: Human (Homo sapiens).  
  - **Study type**: High-throughput sequencing (not arrays).  
  - **Supplementary files**: Typically `.txt` for count matrices.  
  - **Sample size**: At least 5 samples in total (preferably more).  
- Avoid datasets that are **only** raw FASTQ files, microarray `.CEL` files, or incomplete metadata.

## Next Steps
1. **Claim dataset**: Post its GEO accession (or equivalent ID) on the course wiki.  
2. **Instructor approval**: The teaching team will verify that it meets requirements (species, sample counts, data format).  
3. **Begin Analysis**: Once approved, proceed to normalization, differential expression, and downstream pathway/network analyses.


# Lecture 3: Types of Expression Data

## Overview
This lecture covers experimental platforms for **gene expression measurement**:
- **Microarrays**  
- **RNA-seq** (bulk & single-cell)  
- **Proteomics** (mass spectrometry)  

Can select a dataset from one of these, with a **strong recommendation for bulk RNA-seq**.

---

## Key Points

### **Gene Expression Data**
- Measures **mRNA levels** for thousands of genes in a single experiment.  
- Modern **genomics-scale** technologies provide large-scale expression snapshots.

### **Choosing a Dataset**
- **Recommendation**:  
  - **Use bulk RNA-seq** (most practical).  
  - **Avoid single-cell RNA-seq** (too large & complex).  
  - **Avoid microarrays** (outdated, limited detection).  
  - **Proteomics** is interesting but harder to find/process in GEO.

### **Microarrays**
- Uses **hybridization** to detect mRNA levels.  
- **Limitations**:  
  - Can only measure pre-selected genes.  
  - Prone to **cross-hybridization** and noise.  
- Being replaced by **RNA-seq**.

### **RNA-seq (Bulk)**
- **Most recommended** platform for this course.  
- **Key steps**:  
  1. **Sample Prep** (RNA extraction & fragmentation).  
  2. **Sequencing** (short-read, often Illumina).  
  3. **Alignment & Quantification** (e.g., HTSeq).  
  4. **Filtering & Normalization** (removing biases).  
  5. **Differential Expression Analysis** (DESeq2, edgeR, limma voom).  

- **Important considerations**:
  - **Sample size**: ≥3 control vs. 3 treatment.  
  - **Read depth**: 10–30M reads/sample.  
  - **Read length**: Short vs. long reads.  
  - **Single-end vs. paired-end sequencing**.  

### **Single-cell RNA-seq**
- Measures expression at **single-cell resolution**.  
- **Computationally intensive & large**—not recommended.

### **Proteomics (Mass Spec)**
- Measures **protein levels**, not mRNA.  
- Uses **mass spectrometry** for protein ID & quantification.  
- Covers **fewer proteins** than RNA-seq detects transcripts.  
- **Less available** in GEO compared to RNA-seq.

---

## Summary
- Various technologies capture gene expression, each with **biases**.  
- **Bulk RNA-seq** is the best option for this course.  
- First assignment: **Find, clean, and document a dataset** (preferably bulk RNA-seq).  
- Understanding the technology used is key for **proper analysis**.
