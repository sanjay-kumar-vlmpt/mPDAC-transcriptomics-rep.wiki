**Pages:** [[Home]] · [[Data, tools, and pipelines]] · [[Results]]

# Data, tools, and pipelines

## Dataset Strategy

| Dataset | Type | Purpose | Status |
|---|---|---|---|
| TCGA-PAAD | Bulk RNA-seq | Discovery, survival, subtype analysis | Complete (this wiki) |
| GSE154778 | scRNA-seq (10x), 10 primary + 6 metastatic PDAC | Core mPDAC comparison at cell level | Done (Phase 3) |
| GSE71729 | Microarray (Agilent), primary, metastatic and normal tissues | Validation; subtype score; first metastasis comparison | In progress (Phase 2) |
| GSE21501 | Microarray (Agilent 4x44K), resected primary PDAC | Planned survival validation | Not independent: 89/102 survival patients overlap GSE71729 |
| GSE155698, GSE212966 | scRNA-seq | Additional tumour microenvironment context | Planned |
| TCGA Pan-Cancer, GTEx | Bulk | Cross-cancer and normal-tissue specificity | Planned |

> **TCGA-PAAD and metastasis.** The dataset has 183 samples, of which 178 are labelled primary tumour, 4 solid tissue normal and 1 metastatic. Most tumours are Stage IIA or IIB, with only 3 Stage IV. It cannot answer metastasis-specific questions.

## Computational Environment

| Component | Details |
|---|---|
| OS | Windows 11 |
| R | 4.5.2 (RStudio) |
| Key packages | TCGAbiolinks, SummarizedExperiment, DESeq2, org.Hs.eg.db, clusterProfiler, enrichplot, ggplot2, ggrepel, pheatmap, survival, survminer, GEOquery, limma, Seurat 6.0.1 |
| Version control | GitHub |

## Analysis Pipeline

Each step names the script that runs it (steps 7–15 match script numbers 07–15).

### Phase 1: TCGA-PAAD

#### 1. Data retrieval

**Script:** `scripts/01_download_tcga.R`

TCGA-PAAD gene-level counts (STAR - Counts workflow, GRCh38) were retrieved from the GDC portal with TCGAbiolinks. Alignment and quantification were performed upstream by the GDC.

Upstream alignment (STAR) and gene-level quantification were performed by the GDC mRNA analysis pipeline, not in this project.

```r
query <- GDCquery(project = "TCGA-PAAD",
                  data.category = "Transcriptome Profiling",
                  data.type = "Gene Expression Quantification",
                  workflow.type = "STAR - Counts")
GDCdownload(query, directory = "data/raw/TCGA-PAAD")
tcga_data <- GDCprepare(query, directory = "data/raw/TCGA-PAAD")
```

**Output:** a SummarizedExperiment with 60,660 genes x 183 samples and 133 clinical variables. Raw counts come from the `unstranded` assay.

#### 2. Sample and gene filtering

**Script:** `scripts/02_preprocess.R`

1. **Sample type.** The one metastatic sample was removed, leaving 178 primary tumours and 4 normals.
2. **Low-count genes.** Genes with at least 10 counts in at least 10 samples were kept (60,660 to 26,667).
3. **Annotation.** Ensembl IDs (version suffix removed) were mapped to HGNC symbols with `org.Hs.eg.db`; genes without a symbol were dropped (26,667 to 20,829). 24 duplicate symbols were renamed by DESeq2.
4. **Confirmed PDAC cohort.** `sample_type` does not separate PDAC from other pancreatic tumours. Tumours were therefore restricted to those carrying the TCGA paper's histology annotation (`paper_Histological.type.by.DCC`), giving **150 tumours**. The final analysis cohort is **150 tumours + 4 normals**. See the cohort correction log on the [[Results]] page.

```r
keep_genes <- rowSums(count_matrix_filtered >= 10) >= 10
confirmed  <- is_tumor & !is.na(clinical_filtered$paper_Histological.type.by.DCC)
keep       <- confirmed | is_normal
```

The gene filter was applied before the cohort correction and was not repeated.

#### 3. Differential expression

**Script:** `scripts/03_deseq2_confirmed150.R`

DESeq2 (negative binomial model, Wald test) compared tumour with normal, with Normal as the reference level. Significance: padj < 0.05 (Benjamini-Hochberg); the high-confidence set also requires abs(log2FC) > 1.

```r
dds2 <- DESeqDataSetFromMatrix(countData = counts_conf, colData = info_conf,
                               design = ~ condition)
dds2 <- DESeq(dds2)
res2 <- results(dds2, contrast = c("condition", "Tumor", "Normal"), alpha = 0.05)
```

#### 4. Visualisation

**Script:** `scripts/03_deseq2_confirmed150.R`

The volcano plot uses ggplot2 with ggrepel labels. The heatmap shows the top 25 up and 25 down genes by padj, using variance-stabilised values (`vst()`), scaled per gene, with Condition and Moffitt subtype annotation bars.

#### 5. Pathway enrichment

**Script:** `scripts/04_enrichment.R`

Up- and downregulated genes were analysed separately with `enrichGO()` (Biological Process) and `enrichKEGG()` (human), using Benjamini-Hochberg adjustment. Gene symbols were converted to Entrez IDs with `bitr()`. The default gene background was used.

#### 6. Survival and subtype analysis

**Script:** `scripts/05_subtype_purity.R` and `scripts/06_survival.R`

Overall survival used days to death for deceased patients and days to last follow-up for the rest. Methods: Kaplan-Meier curves with the log-rank test, and Cox proportional hazards models. Subtype association used Fisher's exact test, and group comparisons used the Wilcoxon rank-sum test. Subtype labels are the TCGA paper's Moffitt classification (basal-like, classical).

#### 7. Basal vs classical (tumour-only)

**Script:** `scripts/07_basal_vs_classical.R`

The 150 tumours were compared by Moffitt subtype (65 basal, 85 classical) with DESeq2 (`design = ~ subtype`, classical as reference), using raw counts from the confirmed cohort and no normal samples. High-confidence genes: padj < 0.05 and |log2FC| > 1. Tumour purity (ABSOLUTE) was compared between subtypes with the Wilcoxon test. Overlap with the 49-gene Moffitt signature was counted (circularity check), and GO Biological Process enrichment was run separately on genes higher in each subtype.


### Phase 2: GSE71729 and GSE21501

#### 8. GSE71729 setup and validation

**Script:** `scripts/08_gse71729_setup_validation.R`

The series matrix was downloaded with `GEOquery::getGEO()`. Sample information came from the parsed channel-2 columns (channel 1 is a common reference RNA not used in the values). Primary tumours (145) were compared with normal pancreas (46) using limma (`lmFit`, `eBayes`, `topTable`) after removing genes at or below 1 in more than half the normal samples. Gene symbols were updated with `limma::alias2SymbolTable()`. Replication of TCGA genes required padj < 0.05 in the same direction; fold-change agreement used Spearman correlation. Subtype enrichment in metastases used Fisher's exact test.

#### 9. PSCA follow-up and control panel

**Script:** `scripts/09_psca_and_control_panel.R`

Survival used months to death or last follow-up (125 primaries with data), with Kaplan-Meier, log-rank and Cox models (PSCA continuous on the log2 scale; subtype as covariate). PSCA was compared between subtypes with the Wilcoxon test. A limma basal vs classical comparison of GEO primaries was added. The positive-control panel required five filters across TCGA and GSE71729 (see Results).

#### 10. Basal-classical score and metastases

**Script:** `scripts/10_subtype_score_metastasis.R`

Each Moffitt signature gene's direction was taken from the TCGA and GEO basal vs classical results (kept only where both agreed). Genes were z-scored across all non-cell-line samples; score = mean basal z minus mean classical z. Scores were compared between metastases and primaries (Wilcoxon), with normal organ samples used as the background for each metastatic site.


#### 11. Liver metastasis genes

**Script:** `scripts/11_liver_metastasis_genes.R`

Liver metastases were compared with primaries using limma with the basal-classical score and a tumour-content score (mean z of control-panel genes) as covariates, and separately with normal liver. A gene was kept if it changed by more than 2-fold (padj < 0.05) against primaries and in the same direction against normal liver (padj < 0.05). Down genes that were normal-pancreas tissue genes (significantly lower in primaries than normal pancreas, logFC < -1) were removed, plus islet genes (PPY, PPY2, CPE) by hand. GO BP enrichment was run on the final lists.

#### 12. GSE21501 processing and overlap check

**Script:** `scripts/12_gse21501_overlap_check.R`

Values are log2 ratios (sample Cy5 / common reference Cy3). Control spots and unannotated probes were removed and probes averaged per gene (19,749 genes). Patient overlap with GSE71729 was tested without IDs: each gene was centred within its own dataset (which removes the ratio vs intensity difference, since the common reference is constant per gene), samples were correlated across datasets, and a pair was called the same patient if r > 0.6 and survival months were identical.

### Phase 3: GSE154778 single-cell

#### 13. Loading, QC, clustering and cell types

**Script:** `scripts/13_gse154778_qc_clustering.R`

Per-sample 10x files were read with `Seurat::ReadMtx` using Ensembl IDs, and only IDs present in all 16 samples were kept (names taken from the newest gene list). Cells were kept with 300-7,000 genes, at least 1,000 UMIs, < 20% mitochondrial and < 5% haemoglobin reads. Data were log-normalised; 2,000 variable genes (mitochondrial and haemoglobin genes removed) were scaled and reduced by PCA; 20 PCs were used for the neighbour graph, Louvain clustering (resolution 0.5) and UMAP. Clusters were labelled from canonical markers (dot plot) and `FindAllMarkers`; epithelial clusters of uncertain identity were judged against normal-duct (CFTR, SLC4A4) and cancer-associated (CEACAM6, TFF1) genes.

#### 14. Program scores and metastasis vs primary

**Script:** `scripts/14_gse154778_programs.R`

Cells were scored with `AddModuleScore` for the Moffitt basal and classical genes, MHC class II genes and a core hypoxia set. For each patient the median score was taken across cancer cells (at least 30) or macrophages (at least 10), and metastases were compared with primaries by Wilcoxon test, with and without MET05. Robustness checks: correlation of cancer-cell MHC class II with macrophage content; removal of cancer cells containing immune RNA (PTPRC, CD68, C1QA, TYROBP); individual MHC class II genes in macrophages.

#### 15. Macrophage subclusters

**Script:** `scripts/15_gse154778_macrophage_subtypes.R`

Macrophages were subset from the scored object; 2,000 variable genes were re-selected and scaled within macrophages, and 12 PCs (elbow plot) were used for the neighbour graph, Louvain clustering (resolution 0.3) and UMAP. Subclusters were labelled from markers of liver-resident (CD5L, VSIG4, MARCO, TIMD4), monocyte-like (S100A8/9, VCAN, FCN1, LYZ), tumour-associated (SPP1, APOE, C1Q, TREM2) and dividing (MKI67) macrophages. The script stops if subcluster sizes differ from the expected values, so labels cannot be attached to the wrong clusters. MHC class II scores (from script 14) were summarised per subcluster, with and without cells carrying any EPCAM or KRT19 read.

---

## Repository structure

All code is in the main repository:

```
scripts/
  00_install_packages.R      one-time package installation
  01_download_tcga.R         TCGA-PAAD download
  02_preprocess.R            sample + low-count filtering, gene annotation
  03_deseq2_confirmed150.R   cohort, DESeq2, volcano plot, heatmap
  04_enrichment.R            GO BP and KEGG
  05_subtype_purity.R        Moffitt subtype and purity checks
  06_survival.R              Kaplan-Meier, log-rank, Cox
  07_basal_vs_classical.R    tumour-only subtype comparison, GO, volcano
  08_gse71729_setup_validation.R  GEO download, limma tumour vs normal, TCGA replication
  09_psca_and_control_panel.R     PSCA survival/subtype, GEO basal vs classical, control panel
  10_subtype_score_metastasis.R   basal-classical score, organ background, metastases vs primaries
  11_liver_metastasis_genes.R     liver-met genes beyond subtype, tumour content and tissue background
  12_gse21501_overlap_check.R     GSE21501 processing and patient-overlap check with GSE71729
  13_gse154778_qc_clustering.R    single-cell: loading, QC, clustering, cell-type labels
  14_gse154778_programs.R         single-cell: program scores, metastasis vs primary per cell type
  15_gse154778_macrophage_subtypes.R  single-cell: macrophage subclusters and MHC class II
results/tables/              DESeq2, DEG and enrichment tables (_confirmed150)
results/figures/             figures
legacy/                      original 178-tumour script (superseded)
```

`data/` is not tracked; scripts 01 and 02 regenerate it.
