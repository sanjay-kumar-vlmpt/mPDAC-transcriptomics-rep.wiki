Data
Bulk RNA-Seq datasets
1. TCGA-PAAD from TCGA via GDC Portal (Completed until DEG analysis and visualization) (May 2026)
2. GSE71729 from NCBI GEO (June 2026)
3. GSE21501 from NCBI GEO (June 2026)

Single-cell RNA-SEQ, and Cross-cancer specificity datasets are yet to be decided (June 2026)

After DEG analysis of all datasets, the following will be performed:
* Pathway enrichment analysis — GO and KEGG (clusterProfiler)
* Survival analysis — Kaplan-Meier on TCGA clinical data
* Download and process GEO validation datasets (GSE71729, GSE21501)
* Validate top biomarker candidates in independent cohorts
* Download and process single-cell datasets (GSE154778)
* Single-cell clustering and cell type annotation (Seurat)
* Bulk-single-cell integration for cell-type-resolved biomarker analysis
* Pan-cancer specificity checks (TCGA Pan-Cancer Atlas)
* Normal tissue expression validation (GTEx) 

Tools
Operating System: Windows 11
R version 4.5.2
RStudio Latest
Key packages: TCGAbiolinks, DESeq2, Seurat, ggplot2, clusterProfiler, pheatmap, org.Hs.eg.db
Data storage: Local — /mPDAC_Project/
Version control: GitHub

Pipeline

Data Retrieval
Tool: TCGAbiolinks R package
TCGA-PAAD RNA-seq data was retrieved directly from the GDC portal using TCGAbiolinks. Data was downloaded as STAR-generated raw counts aligned to the GRCh38 reference genome. Upstream processing (quality control, trimming, alignment, and quantification) was performed by the TCGA consortium.

Output: data/processed/tcga_paad_raw.rds — SummarizedExperiment object contained 60,660 genes × 183 samples with 133 clinical variables per patient.

Quality Control & Filtering
Three filtering steps were applied:
Sample filtering
1. Removed the 1 metastatic sample, retaining 178 primary tumours and 4 solid tissue normal samples.
2. Genes with fewer than 10 counts in fewer than 10 samples were removed to eliminate noise.
3. Genes without a recognised HGNC symbol were removed during annotation.

Output: data/processed/tcga_paad_counts_annotated.rds

Gene Annotation
Tool: org.Hs.eg.db, AnnotationDbi
Ensembl gene IDs (e.g. ENSG00000000003.15) were converted to HGNC gene symbols (e.g. TSPAN6) for biological interpretability. Version suffixes were removed before mapping.

Differential Gene Expression Analysis
Tool: DESeq2
DESeq2 was used to identify differentially expressed genes between primary tumour and normal pancreatic tissue. The negative binomial model was applied with Wald testing.

Significance thresholds:

Adjusted p-value (Benjamini-Hochberg) < 0.05
|log2 Fold Change| > 1 (minimum 2-fold change)

Visualisation
Tools: ggplot2, ggrepel, pheatmap
Two figures were generated:
Volcano plot — all 20,829 genes plotted by log2FC vs -log10(padj), with significant DEGs highlighted and top genes labelled.
Heatmap — scaled expression of top 50 DEGs (25 up + 25 down) across all 182 samples, with hierarchical clustering of both genes and patients.

Results:

Volcano plot: Upregulated and Downregulated (PDAC and Normal)
<img width="845" height="484" alt="image" src="https://github.com/user-attachments/assets/80d9bb43-1461-457a-ab94-161194d4bdd8" />
Summary: The volcano plot provides an initial insight into the top 5 upregulated and downregulated genes.
UPREGULATED
1. Sucrase-isomaltase (_SI_) showing aberrant expression.
2. Apolipoprotein (_APOC3_) causing lipid metabolism dysregulation in PDAC.
3. Cancer-testis antigen (_CT83_), which shows tumour-specific expression.
4. Defensin (_DEFA5_) involved in immune dysregulation.
5. Prostate stem cell antigen (_PSCA_), which is a known PDAC marker 

DOWNREGULATED
1. _EEF1A1P24_ Translation-related pseudogene
2. Scavenger receptor _STAB2_ 
3. NK cell receptor _KLRF1_
4. Histone _H3-5_ 
5. _CCML2_



Heatmap: Upregulated and Downregulated (PDAC and Normal)
<img width="845" height="487" alt="image" src="https://github.com/user-attachments/assets/a1b71d43-7193-4041-9d27-897ded9dbf75" />


 