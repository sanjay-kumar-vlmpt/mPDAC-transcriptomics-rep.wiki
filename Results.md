**Pages:** [[Home]] · [[Data, tools, and pipelines]] · [[Results]]

# Phase 1: TCGA-PAAD

> Phase 1 compares primary PDAC with normal pancreas and is **not metastasis-specific** (TCGA-PAAD has one metastatic sample). Phase 2 adds validation and a first metastasis comparison in GSE71729; Phase 3 compares metastatic and primary cells directly with single-cell data (GSE154778).


### Differential expression (150 confirmed tumours vs 4 normals)

| Category | Count |
|---|---|
| Genes tested | 20,829 |
| Significant (padj < 0.05) | 1,229 (699 up, 530 down) |
| High confidence (padj < 0.05 and abs(log2FC) > 1) | 1,090 (664 up, 426 down) |

![Volcano plot](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/volcano_confirmed150.png?raw=true)
*Volcano plot, 150 confirmed tumours vs 4 normals. SI and CT83 have zero expression in all four normals, so their fold changes are inflated and should not be read as effect sizes.*

![Heatmap](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/heatmap_top50_confirmed150.png?raw=true)
*Top 50 DEGs. Genes were selected for tumour-vs-normal difference, so the separation of normals from tumours is expected and is not independent evidence.*

**Selected genes**

| Gene | log2FC | padj | Note |
|---|---|---|---|
| SI | 22.8 | 6.2e-24 | Zero counts in all 4 normals; expressed in a minority of tumours; fold change inflated |
| CT83 | 21.6 | 6.7e-14 | Same pattern; tumour median is 0 |
| PSCA | 6.8 | 3.4e-07 | Consistent tumour-vs-normal increase |
| AFAP1-AS1 | 4.8 | 3.4e-07 | Upregulated; not yet interpreted |
| AGR2 | 3.9 | 2.5e-06 | Gut-type secretory gene |
| ERN2 | 3.9 | 3.7e-06 | Gut-type secretory gene |
| ITGAD | -4.0 | 2.3e-06 | Downregulated |
| CCM2L | -2.4 | 2.5e-06 | Downregulated |
| STAB2 | -4.9 | 2.6e-06 | Downregulated |
| H3-5 | -2.5 | 2.6e-06 | Downregulated |

The earlier 178-tumour analysis ranked APOC3 and DEFA5 near the top (log2FC about 21 and 20). In the confirmed cohort APOC3 is weak (log2FC 7.9, padj 0.011) and DEFA5 is not significant (padj 0.24), so neither is reported as a top gene.

### Pathway enrichment

| Direction | Main terms | Strongest padj |
|---|---|---|
| Up, GO | Digestion, digestive system process, epidermis and skin development, gastrointestinal epithelium maintenance, mitotic nuclear division | 1e-10 (digestion) |
| Up, KEGG | Cornified envelope formation, linoleic and arachidonic acid metabolism, cytochrome P450 metabolism, fat digestion and absorption | 3e-09 (cornified envelope) |
| Down, GO | Leukocyte and cell activation in immune response, immune effector processes, lymphocyte proliferation | 2e-17 |
| Down, KEGG | Chemokine signalling, B cell receptor signalling, NK cell cytotoxicity, cytokine-receptor interaction | 1e-10 (chemokine) |


![GO upregulated](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GO_BP_up_confirmed150.png?raw=true)

![GO downregulated](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GO_BP_down_confirmed150.png?raw=true)

![KEGG upregulated](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/KEGG_up_confirmed150.png?raw=true)

![KEGG downregulated](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/KEGG_down_confirmed150.png?raw=true)

*Full enrichment tables are in `results/tables/`.*

**Interpretation.** Upregulated genes split into gut-like and epidermal programs, plus cell-division genes. Downregulated genes are overwhelmingly immune-associated. In bulk data this reflects lower immune-associated expression, which cannot be separated from fewer immune cells in the sample: KLRF1 correlates inversely with tumour purity (Spearman rho = -0.41, p = 1.8e-07; 150 tumours with purity estimates). Single-cell data are needed to separate the two explanations.

### Subtype analysis (Moffitt classification)

| Comparison | Result |
|---|---|
| SI expressed (10+ counts) vs Moffitt subtype | Enriched in classical tumours; Fisher p = 0.007, odds ratio 0.38 for basal (95% CI 0.18 to 0.78) |
| 8-gene gut-type score (SI, AGR2, ERN2, TFF2, MUC13, MUC5B, CAPN8, AQP5), classical vs basal | Median 12.0 vs 10.9 (variance-stabilised scale); Wilcoxon p = 2.2e-10 |
| 40-gene epidermis development score, basal vs classical | Median 10.26 vs 10.07; p = 0.003; a small effect |
| Overall survival, basal vs classical | Median 486 vs 652 days; log-rank p = 0.08 (trend, not significant) |

The 8 gut-type genes were chosen by inspecting the heatmap, so this test is exploratory. Subtype labels were derived from expression in the same samples, so these results confirm consistency with the subtype definitions and are not independent discoveries.

### Survival analysis

**PSCA** (all versions run):

| Analysis | Patients | Result |
|---|---|---|
| Median split, log-rank | 150 confirmed | p = 0.06 |
| Cox, PSCA (log2 counts + 1) + age | 150 | HR 1.10 per log2 unit (95% CI 1.01 to 1.19), p = 0.024 |
| Cox, PSCA + subtype + purity + age | 149 | HR 1.08 (95% CI 0.995 to 1.176), p = 0.065 |

![KM PSCA](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/KM_PSCA_confirmed150.png?raw=true)
*Kaplan-Meier curves for PSCA high vs low (median split), 150 confirmed tumours; log-rank p = 0.059.*

The direction is the same in every version (higher PSCA, worse survival) and the hazard ratio is stable at about 1.08 to 1.10 per log2 unit; the p-value ranges from 0.024 to 0.065 depending on the covariates. PSCA also correlates with tumour purity (rho = 0.26). It is a candidate for independent validation, not an established prognostic marker.

**Other genes** (150 confirmed tumours, 82 deaths; median split on raw counts, same method as PSCA):

| Gene | Groups (High / Low) | Deaths observed vs expected (High) | Log-rank p |
|---|---|---|---|
| SI | 73 / 77 | 40 vs 41.1 | 0.8 |
| KLRF1 | 75 / 75 | 43 vs 46.6 | 0.4 |

Neither gene separates survival. SI's tumour-vs-normal signal reflects being switched on in tumours rather than marking prognosis, and KLRF1 (an NK-cell gene) shows no protective effect at this sample size. Earlier 178-tumour results (SI p = 0.9, KLRF1 p = 0.5) agree.

### Basal vs classical subtypes (tumour-only comparison)

**Script:** `scripts/07_basal_vs_classical.R`

To avoid relying on the 4 normal samples, the 150 tumours were compared with each other by Moffitt subtype (65 basal, 85 classical) using DESeq2, with classical as the reference.

| Category | Count |
|---|---|
| Significant (padj < 0.05) | 4,659 (2,130 higher in basal, 2,529 higher in classical) |
| High confidence (padj < 0.05 and abs(log2FC) > 1) | 815 (280 basal, 535 classical) |
| Moffitt signature genes recovered | 36 of 49 (17 basal, 19 classical) |
| Tumour purity, basal vs classical | Median 0.315 vs 0.340; Wilcoxon p = 0.77 |

![Basal vs classical volcano plot](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/volcano_basal_vs_classical.png?raw=true)
*Bold labels are Moffitt signature genes.*

| Direction | Top GO BP terms | Strongest padj |
|---|---|---|
| Higher in basal | Epidermis development, keratinocyte differentiation, keratinization, intermediate filament organisation | 3.5e-21 |
| Higher in classical | Digestion, digestive system process, xenobiotic metabolism, intestinal absorption | 6.5e-20 |

**Interpretation.** Basal tumours express a squamous, keratinocyte-like program (KRT5, KRT6A, KRT14, IVL, S100A2) together with TP63 and EMT-associated genes (SNAI2, CDH2, HMGA2, SERPINE1, TGFB2). Classical tumours express a gut-like absorptive and metabolic program (FMO5, TM4SF20, ITLN1, SLC13A2). The gut and epidermal programs that were both upregulated in tumour vs normal therefore belong largely to different tumours. Purity does not differ between subtypes, so the differences are not explained by overall tumour-cell content, though stromal contributions (for example to EMT genes) cannot be excluded in bulk data.

**Caveat.** Subtype labels were derived from expression in these same samples, so subtype-defining genes are expected to rank highly. The non-signature genes (for example GSDMC, IL20RB, PTGES, C16orf74) are candidates for follow-up, not findings.

---

# Phase 2: Validation and metastasis in GSE71729

> GSE71729 (Moffitt et al. 2015) is an Agilent two-colour microarray dataset: 145 primary tumours, 46 normal pancreas, 61 metastases (25 liver), 88 normal tissues from other organs and 17 cell lines. Values are log2 single-channel intensities, already collapsed to genes and quantile normalised, so limma (not DESeq2) was used. Gene symbols from ~2013 were updated to current names before comparing with TCGA.

### Validation of tumour vs normal

**Script:** `scripts/08_gse71729_setup_validation.R`

| Measure | Result |
|---|---|
| limma, 145 tumours vs 46 normals (padj < 0.05, abs(logFC) > 1) | 285 up, 175 down |
| TCGA upregulated genes replicated (significant, same direction) | 343 of 531 measured (65%) |
| TCGA downregulated genes replicated | 71 of 324 measured (22%) |
| Fold-change agreement (Spearman) | rho = 0.40, p < 2.2e-16 |

| Gene | TCGA | GSE71729 | Verdict |
|---|---|---|---|
| PSCA | log2FC 6.8 | logFC 1.77, padj 1.3e-10 | Replicates |
| AGR2, TFF2 | Up | logFC 2.4-2.5, padj ≤ 3e-07 | Replicate |
| CT83 | Up (on/off) | logFC 0.87, padj 1.6e-04 | Same direction, modest |
| SI | Up 22.8 (zero-count artefact) | logFC 0.05, not significant | Does not replicate |
| KLRF1 | Down | logFC -0.05, not significant | Does not replicate |

**Interpretation.** The upregulated tumour programs are robust across cohorts and technologies. The downregulated, mainly immune, genes largely do not replicate, supporting the Phase 1 concern that they reflected tissue composition of the 4 TCGA normals rather than tumour biology.

### PSCA: tumour marker, not prognostic

**Script:** `scripts/09_psca_and_control_panel.R`

Verdict rules were set before testing (replicates = HR > 1 with p < 0.05).

| Analysis (125 patients, 84 deaths) | Result |
|---|---|
| Median split, log-rank | p = 0.28 |
| Cox, PSCA per doubling | HR 1.08 (95% CI 0.94-1.24), p = 0.29 |
| Cox, adjusted for subtype | PSCA HR 1.03, p = 0.71 |
| PSCA basal vs classical | Higher in basal: TCGA p = 0.005, GEO p = 0.07 |

![KM PSCA GSE71729](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/KM_PSCA_GSE71729.png?raw=true)

**Interpretation.** Inconclusive by the pre-set rules: same direction as TCGA, similar effect size, not significant, and largely explained by subtype. PSCA is reproducibly higher in PDAC than in normal pancreas but is not a useful prognostic marker, and it is basal-leaning.

### Basal subtype predicts worse survival

| Analysis | Result |
|---|---|
| Log-rank, basal (36) vs classical (89) | p = 0.005 |
| Cox, basal vs classical (with PSCA) | HR 1.86 (95% CI 1.14-3.03), p = 0.012 |

In TCGA this was a trend (p = 0.08). Across both cohorts, subtype is the strongest prognostic signal tested.

### Positive-control gene panel

To check future datasets, genes were selected that are (1) up in tumours in TCGA (log2FC > 2, padj < 0.05), (2) up in GSE71729 (logFC > 1, padj < 0.05), (3) subtype-neutral in TCGA and (4) in GSE71729 (abs(log2FC) < 0.5 basal vs classical), and (5) well expressed (baseMean ≥ 100).

| Filter step | Genes |
|---|---|
| Up in both datasets | 78 |
| + subtype-neutral in TCGA | 24 |
| + well expressed | 23 |
| + subtype-neutral in GSE71729 | **20** |

Panel (top 10 by GEO fold change): TMPRSS4, S100P, B3GNT3, STYK1, TSPAN1, PTK6, FXYD3, GALNT5, PHLDA2, ABHD17C. Full list: `results/tables/positive_control_panel.csv`. PSCA correctly fails the neutrality filters.

Most tumour-up genes (54 of 78) are subtype-linked, so much of "tumour vs normal" reflects one subtype's program. Because normal pancreas is largely acinar, some panel genes may be ductal-identity genes rather than cancer-specific; they are controls, not PDAC markers.

### Basal-classical score and metastases

**Script:** `scripts/10_subtype_score_metastasis.R`

A portable score was built from the Moffitt signature: mean z-score of basal genes minus mean z-score of classical genes. All 49 genes pointed the same direction in TCGA and GSE71729 (25 basal, 24 classical); 23 + 23 were usable (ANXA8L1, CTSV and PRR15L carry old names in GEO). The score separates labelled subtypes (basal 0.81 vs classical -0.42, p < 2.2e-16; expected, as labels came from this dataset).

![Score by organ](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE71729_score_by_organ.png?raw=true)

Normal tissues score near 0 (liver -0.12 to vessel 0.46), because they express neither program; tissue mixed into a metastasis therefore pulls the score towards 0.

| Comparison | Median score | p |
|---|---|---|
| Primaries (145) | -0.19 | |
| All metastases (61) | 0.10 | 0.015 |
| Liver metastases (25) | 0.28 | 0.010 |
| Normal liver (background) | -0.12 | |
| Lung metastases (8) | -0.45 | too few to test |

![Primaries vs metastases](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE71729_score_primary_vs_met.png?raw=true)

By subtype labels, basal makes up 29% of primaries and 52% of metastases (Fisher OR 2.7, 95% CI 1.4-5.3, p = 0.002).

**Interpretation.** Metastases, especially liver metastases, lean more basal than primary tumours. For liver this cannot be explained by organ background, which pushes the other way. The shift is modest and the groups overlap. The label-based and score-based results use the same samples and genes, so they are one finding measured two ways, not independent confirmation.

**Caveats.** Sample titles do not identify patients, so metastases may share patients (p-values may be optimistic); metastases likely represent later-stage disease than resected primaries; bulk tissue cannot show which cells carry the program.

### Liver metastasis genes beyond subtype and tissue background

**Script:** `scripts/11_liver_metastasis_genes.R`

A bulk metastasis sample is a mixture of cancer cells and the host organ, and a mixture cannot exceed both of its ingredients. Liver metastases (25) were compared with primaries (145) using limma adjusted for the basal-classical score and a tumour-content score (mean z of 17 control-panel genes; liver metastases had higher tumour content, 0.44 vs 0.19, p = 0.025). Genes were kept only if they also differed in the same direction from normal liver (27), and down genes were removed if they were normal-pancreas tissue genes (primaries contain pancreas).

| Stage | Up | Down |
|---|---|---|
| Naive (no adjustment) | 445 | 608 |
| Adjusted for subtype + tumour content | 465 | 534 |
| Beyond liver background | 32 | 87 |
| Also excluding pancreas tissue genes | **32** | **78** |

About 90% of naive "metastasis genes" were explained by liver tissue in the samples. Nine pancreas tissue genes were removed (ABCC8, CTRC, DPT, SLC4A4, GSTA2, GSTA5 automatically; islet genes CPE, PPY, PPY2 by hand, because islets persist inside tumours and escape the automatic filter).

| Direction | Genes / GO | Interpretation |
|---|---|---|
| Lower in liver metastases | HLA-DRA, HLA-DPA1/DPB1, HLA-DRB1, CD74, CXCL9, TRIM22, VCAM1; GO: MHC class II antigen presentation (9/72, padj 9e-16) | Less antigen presentation and interferon-driven T-cell recruitment signal: liver metastases may be immunologically colder than primaries |
| Higher in liver metastases | HK2, VEGFA, NDRG1, SLC5A3, SLC45A4; GO: response to hypoxia (padj 0.11, not significant) | Hint of a low-oxygen, glycolytic program; may be an artefact of autopsy sampling (post-mortem ischaemia) |

**Caveats.** Bulk data cannot show which cells change (for example, fewer antigen-presenting immune cells vs cancer cells switching MHC class II off). Metastases were likely sampled at autopsy, and patient structure is unknown. Beyond the basal shift, no strong cancer-cell-intrinsic program emerged. Single-cell data (GSE154778) is needed to resolve the cell of origin.

### GSE21501: not an independent cohort

**Script:** `scripts/12_gse21501_overlap_check.R`

GSE21501 (Stratford et al. 2010; Agilent 4x44K two-colour arrays, log2 sample/reference ratios) was planned as a third, independent survival cohort: 132 primary tumours, 102 with survival (resected patients from Johns Hopkins, NorthShore and Northwestern). It comes from the same lab and platform as GSE71729, so patient overlap was checked first. With no shared patient IDs, each gene was centred within its own dataset and every GSE21501 sample was correlated with every GSE71729 primary.

| Measure | Result |
|---|---|
| Unrelated tumour pairs, median correlation | -0.01 |
| GSE21501 samples whose best GSE71729 match has r > 0.6 and identical survival months | **89 of 102 (87%)** |
| Remaining, possibly independent patients | about 10 (too few for survival analysis) |

![GSE21501 overlap](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE21501_overlap_histogram.png?raw=true)

**Interpretation.** Most GSE21501 survival patients are the same patients as GSE71729 primaries, so a survival test there would repeat the GSE71729 result and could not count as independent replication. GSE21501 was therefore not used for validation. Two samples were also flagged during processing (P271N, a possible normal sample, and P188T, an IPMN-associated tumour).

---

# Phase 3: Single-cell analysis of primaries and metastases (GSE154778)

> GSE154778 (Lin et al. 2020): 10x Genomics single-cell RNA-seq of 10 primary PDAC (surgical resections) and 6 metastases (core-needle biopsies of living patients: 5 liver, 1 omentum). Single-cell data measures each cell separately, so cancer cells and immune cells can be compared directly instead of inferring them from a tissue mixture.

### Data preparation and quality control

**Script:** `scripts/13_gse154778_qc_clustering.R`

- The samples were processed with three versions of the 10x software, and five of six metastases used a different gene list from the primaries. Matching genes by name would have created false metastasis-vs-primary differences, so genes were matched by Ensembl ID: **30,358 genes** shared by all 16 samples (by name, only 20,283).
- MET02-MET06 contain no mitochondrial reads (removed before upload), so mitochondrial genes were excluded from comparisons and % mitochondrial was only used as a filter where it exists.
- QC (300-7,000 genes, at least 1,000 UMIs, < 20% mitochondrial, < 5% haemoglobin) kept **14,070 of 17,086 cells**. P02 was mostly dying cells (13% kept), P04 had a shallow library (17%) and MET03 was mostly red blood cells (23%).

![QC](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_qc_violin.png?raw=true)

### Cell types

Clustering (20 principal components, resolution 0.5) gave 17 clusters, labelled with marker genes.

| Cell type | Cells | Markers |
|---|---|---|
| Cancer | 9,726 | KRT19, CEACAM6; patient-specific clusters |
| Macrophages | 1,564 | C1QC, TREM2, CD68 |
| Fibroblasts (C7+ and LRRC15+) | 1,472 | DCN, C7, APOD / COL11A1, LRRC15 |
| T/NK cells | 563 | CD3E, CD2, NKG7, TIGIT |
| Ductal, uncertain (P06) | 397 | CFTR, SLC4A4 (normal-duct genes) |
| Endothelial | 348 | VWF, PLVAP |

![Cell types](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_umap_celltype.png?raw=true)

Cancer cells cluster by patient, while normal cells (macrophages, T cells, fibroblasts) mix across patients, as expected. P01 (older 10x chemistry) showed no batch effect. Basal (MET06, LY6D) and classical (P08, REG4) programs are visible in individual patients' cancer cells. MET05's cancer cells express acinar enzymes (CPA1, PRSS1), which is atypical; MET05 contributes about 40% of metastatic cells, so every metastasis result was repeated without it. No hepatocytes were captured, so liver-tissue contamination does not affect this dataset.

Metastases contained no fibroblasts and primaries varied widely in composition (cancer cells 2-84%). This mostly reflects sampling (needle biopsy vs surgical resection), so cell-type proportions were not interpreted as biology.

### Metastasis vs primary within cell types

**Script:** `scripts/14_gse154778_programs.R`

Each cell was scored for gene programs (Seurat `AddModuleScore`), and patients were compared using one value per patient (median across that patient's cells; at least 30 cancer cells or 10 macrophages), so large samples count once.

| Program | Cells | Metastasis median | Primary median | p | Verdict |
|---|---|---|---|---|---|
| **MHC class II** | **Macrophages** | **1.33** | **2.25** | **0.008** (0.019 without MET05) | **Robust** |
| MHC class II | Cancer cells | -0.62 | -0.15 | 0.020; 0.052 after removing cells with immune RNA | Suggestive |
| Hypoxia | Cancer cells | 0.04 | -0.04 | 0.14 | Not significant |
| Basal - classical | Cancer cells | -0.03 | 0.16 | 0.49 | No basal shift |

![Patient scores](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_patient_scores.png?raw=true)

**Interpretation.**
- **Macrophages in metastases express less MHC class II.** Every metastasis lies below almost every primary, the result holds without MET05, and individual genes (HLA-DRA p = 0.008, CD74 p = 0.020, HLA-DRB1 p = 0.029) are each lower. This explains the bulk Phase 2 finding (lower antigen presentation in liver metastases) at the cell level: it is not just fewer macrophages. The subcluster analysis below shows it mainly reflects *which kinds* of macrophages are present.
- **Cancer-cell MHC class II** is also lower, but the difference weakens to borderline after removing cancer cells carrying immune RNA (possible ambient RNA or doublets).
- **Hypoxia** in cancer cells from living patients leans higher in metastases, in the same direction as the bulk result, but is not significant; the autopsy explanation from Phase 2 is neither confirmed nor ruled out.
- **The bulk basal enrichment in metastases was not seen in cancer cells** in this small cohort. The bulk shift may partly reflect non-cancer cells or disease stage.

**Caveats.** Six metastases (five from the liver) against eight primaries; biopsy vs resection; treatment history unknown. Whether CD4+ T cells (the partners of MHC class II) are nearby cannot be tested: dissociation removes spatial information, and too few CD4+ T cells were captured.

### Macrophage subtypes: different cells, not the same cells switched off

**Script:** `scripts/15_gse154778_macrophage_subtypes.R`

The question: is lower macrophage MHC class II in metastases (a) a *different kind* of macrophage, for example liver-resident Kupffer-like cells, or (b) the *same kind* expressing less? The 1,564 macrophages were re-clustered on their own (12 principal components, resolution 0.3) and the six subclusters were labelled with marker genes.

| Subcluster | Cells | % from metastases | Main source | Markers | MHC class II (median) |
|---|---|---|---|---|---|
| 0 C1Q+ APOE+ TAM | 600 | 2.0 | P07 (536) | APOE, C1QA/C, TREM2 | 2.27 |
| 1 Monocyte-like (primary) | 388 | 1.0 | P09 (253) | LYZ, S100A8/9, VCAN | 1.63 |
| **2 Antigen-presenting** | 213 | 6.6 | many primaries | HLA-DRA, HLA-DRB1, CD74 highest | **3.05** |
| 3 Monocyte-like (metastatic) | 163 | 87.1 | MET06 (87), MET04, MET03 | S100A8/9, FCN1, LYZ | 1.72 |
| **4 VSIG4+ MARCO+ SPP1+** | 156 | 94.2 | MET05 (73), MET04 (63) | VSIG4, MARCO, SPP1 | **1.00** |
| 5 Dividing | 44 | 15.9 | mixed | MKI67 | 2.01 |

![Macrophage UMAP](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_macrophage_umap.png?raw=true)

![Macrophage markers](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_macrophage_dotplot.png?raw=true)

![MHC class II by subcluster](https://github.com/sanjay-kumar-vlmpt/mPDAC-transcriptomics-rep/blob/main/results/figures/GSE154778_macrophage_MHCII.png?raw=true)

**Interpretation.**
- **Primary and metastatic macrophages barely overlap.** Subclusters 0-2 are over 93% primary; subclusters 3-4 are 87-94% metastatic.
- **The drop is mainly a change in composition.** The MHC class II-rich antigen-presenting type (2) is nearly absent from metastases, which instead contain the lowest-MHC class II type (4) and monocyte-like cells (3).
- **Like-for-like, no clear suppression.** Monocyte-like cells score similarly in primaries and metastases (1.63 vs 1.72).
- **Subcluster 4 is not classic Kupffer cells.** It expresses VSIG4 and MARCO but lacks CD5L and TIMD4, the most specific markers of liver-resident Kupffer cells. It is more likely made of monocyte-derived macrophages with some liver-niche features; its high SPP1 resembles SPP1+ tumour-associated macrophages described in other cancers.
- **Contamination check.** 27-54% of cells in *every* subcluster carry at least one EPCAM or KRT19 read (ambient cancer RNA). Removing them keeps the ranking (2 highest at 3.06, 4 lowest at 0.92); monocyte-like cells become 1.57 vs 1.35, a small, cell-level difference that cannot be tested here.

**Caveats.** Each subcluster is dominated by one or two patients, so macrophage type and patient cannot be fully separated with 16 patients. Metastases are needle biopsies and primaries are resections: subcluster 3's S100A8/9 and FCN1 profile fits blood monocytes, which biopsies may capture more. Medians are across cells, without a patient-level test. In the violin plot, groups with very few cells (for example metastatic cells in subcluster 1) have misleading shapes.

---

## Cohort Correction Log

The first analysis used all 178 tumours labelled "Primary Tumor". `sample_type` does not distinguish PDAC from other pancreatic tumour types, and this affected the results.

- 28 of the 178 tumours had no annotation in the TCGA paper's curated set of 150 PDAC samples.
- Those tumours had very low PSCA (median 24 counts vs 3,683 in the rest). 24 of the 29 dropped patients sat in the "Low PSCA" group, and they survived better (12 of 29 died).
- This produced a PSCA log-rank p of 0.0025 in the 178-tumour analysis. It was not reproduced in the confirmed cohort (p = 0.06).
- The 28 excluded tumours were 12 infiltrating duct carcinomas, 6 neuroendocrine carcinomas, 5 adenocarcinomas NOS, 2 mucinous adenocarcinomas, 1 basaloid squamous cell carcinoma, 1 undifferentiated carcinoma and 1 adenoma (earlier versions of this wiki said 13 duct carcinomas; the correct number is 12).
- The TCGA paper states that 9 samples with < 1% neoplastic cellularity on central pathology review were held out, but does not list them. In our data, the 12 excluded duct carcinomas have lower tumour content than the 150 (control-panel score median -0.44 vs 0.34, Wilcoxon p = 0.0002), with no duplicate patients. Two to four look tumour-poor (for example TCGA-IB-AAUV: low KRT19, high COL1A1, i.e. stroma-rich), and several are rich in acinar (normal pancreas) signal (PRSS1). Others look like ordinary tumours, so the reason for their exclusion cannot be determined from the data. Neuroendocrine tumours scored as low as normal tissue on the panel, as expected for non-ductal tumours.

DESeq2 was rerun on 150 tumours + 4 normals. 520 of the original 535 high-confidence genes remained, all in the same direction. The first-analysis files are kept for transparency; confirmed-cohort files carry the suffix `_confirmed150`.

---

## Limitations

- **No metastatic samples.** One metastatic sample in 183; nothing here is specific to mPDAC.
- **Four normal samples.** Every tumour-vs-normal result rests on a small reference group, and adjacent normal tissue can carry its own immune and inflammatory changes.
- **Zero-count fold changes.** SI and CT83 have zero counts in all normals; their log2FC values are not effect sizes.
- **Tumour composition.** Bulk data mix tumour, immune and stromal cells; immune-gene results are confounded with purity.
- **Subtype circularity.** Subtype labels come from expression in the same samples.
- **Multiple analyses of PSCA.** All versions are reported; the nominally significant one should not be quoted alone.
- **Cohort definition.** The 150-sample filter follows the TCGA paper's curation. The 12 excluded duct carcinomas are on average tumour-poorer, consistent with the paper's low-cellularity exclusions, but the reason for each individual sample is not published.
- **Not yet done:** proportional-hazards checks for the Cox models, a background gene set of expressed genes for enrichment.
- **No independent validation yet.**

---

## Next Steps

- [x] Rerun SI and KLRF1 survival on the 150-tumour cohort
- [x] Basal vs classical tumour-only DESeq2 (avoids the 4-normal limitation)
- [x] Test whether the basal program is stronger in metastatic cancer cells (GSE154778): not seen
- [x] Check the TCGA paper's reason for excluding the duct carcinomas (12, partly explained by low tumour content)
- [x] Build the `scripts/` files from the analysis code
- [x] GSE154778: Seurat pipeline, primary vs metastatic comparison (scripts 13-14)
- [x] Bulk validation in GSE71729 (Phase 2)
- [x] Liver metastasis genes beyond subtype and liver background (GSE71729)
- [x] Single-cell: macrophages lose MHC class II in metastases; hypoxia not significant (GSE154778)
- [x] Macrophage subtypes: lower MHC class II is mainly a different mix of macrophage types (VSIG4+ MARCO+ SPP1+, not classic Kupffer cells), not the same type expressing less (script 15)
- [x] GSE21501 checked: 89/102 survival patients overlap GSE71729, so not used as an independent cohort
- [ ] Optional later: an independent survival cohort from a different centre (for example GSE62452, GSE57495 or E-MTAB-6134), after an overlap check
- [ ] Pan-cancer and GTEx specificity checks

---

## References

- Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 2014.
- Colaprico A et al. TCGAbiolinks. Nucleic Acids Research, 2016.
- The Cancer Genome Atlas Research Network. Integrated genomic characterization of pancreatic ductal adenocarcinoma. Cancer Cell, 2017.
- Xu S et al. Using clusterProfiler to characterize multiomics data. Nature Protocols, 2024.
- Moffitt RA et al. Virtual microdissection identifies distinct tumor- and stroma-specific subtypes of pancreatic ductal adenocarcinoma. Nature Genetics, 2015.
- Lin W et al. Single-cell transcriptome analysis of tumor and stromal compartments of pancreatic ductal adenocarcinoma primary tumors and metastatic lesions. Genome Medicine, 2020.
- Hao Y et al. Dictionary learning for integrative, multimodal and scalable single-cell analysis (Seurat v5). Nature Biotechnology, 2024.

---

*Wiki last updated: 12 December 2026. Analysis ongoing.*
