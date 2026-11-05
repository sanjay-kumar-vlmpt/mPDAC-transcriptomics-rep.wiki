**Pages:** [[Home]] · [[Data, tools, and pipelines]] · [[Results]]

# Phase 1: TCGA-PAAD

> These results compare primary PDAC with normal pancreas. They are **not metastasis-specific**: TCGA-PAAD has one metastatic sample. Metastasis-specific analysis (GSE154778) has not started.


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

## Cohort Correction Log

The first analysis used all 178 tumours labelled "Primary Tumor". `sample_type` does not distinguish PDAC from other pancreatic tumour types, and this affected the results.

- 28 of the 178 tumours had no annotation in the TCGA paper's curated set of 150 PDAC samples.
- Those tumours had very low PSCA (median 24 counts vs 3,683 in the rest). 24 of the 29 dropped patients sat in the "Low PSCA" group, and they survived better (12 of 29 died).
- This produced a PSCA log-rank p of 0.0025 in the 178-tumour analysis. It was not reproduced in the confirmed cohort (p = 0.06).
- The excluded group included 6 neuroendocrine carcinomas and 13 samples labelled infiltrating duct carcinoma. The reason the paper excluded the duct carcinomas has not been checked.

DESeq2 was rerun on 150 tumours + 4 normals. 520 of the original 535 high-confidence genes remained, all in the same direction. The first-analysis files are kept for transparency; confirmed-cohort files carry the suffix `_confirmed150`.

---

## Limitations

- **No metastatic samples.** One metastatic sample in 183; nothing here is specific to mPDAC.
- **Four normal samples.** Every tumour-vs-normal result rests on a small reference group, and adjacent normal tissue can carry its own immune and inflammatory changes.
- **Zero-count fold changes.** SI and CT83 have zero counts in all normals; their log2FC values are not effect sizes.
- **Tumour composition.** Bulk data mix tumour, immune and stromal cells; immune-gene results are confounded with purity.
- **Subtype circularity.** Subtype labels come from expression in the same samples.
- **Multiple analyses of PSCA.** All versions are reported; the nominally significant one should not be quoted alone.
- **Cohort definition.** The 150-sample filter follows the TCGA paper's curation; the exclusion of 13 duct carcinomas is unverified.
- **Not yet done:** proportional-hazards checks for the Cox models, a background gene set of expressed genes for enrichment.
- **No independent validation yet.**

---

## Next Steps

- [x] Rerun SI and KLRF1 survival on the 150-tumour cohort
- [x] Basal vs classical tumour-only DESeq2 (avoids the 4-normal limitation)
- [ ] Test whether the basal/squamous and EMT programs are stronger in metastases (GSE154778)
- [ ] Check the TCGA paper's reason for excluding 13 duct carcinomas
- [x] Build the `scripts/` files from the analysis code
- [ ] GSE154778: Seurat pipeline, primary vs metastatic comparison
- [ ] Bulk validation: GSE71729, GSE21501
- [ ] Pan-cancer and GTEx specificity checks

---

## References

- Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 2014.
- Colaprico A et al. TCGAbiolinks. Nucleic Acids Research, 2016.
- The Cancer Genome Atlas Research Network. Integrated genomic characterization of pancreatic ductal adenocarcinoma. Cancer Cell, 2017.
- Xu S et al. Using clusterProfiler to characterize multiomics data. Nature Protocols, 2024.
- Moffitt RA et al. Virtual microdissection identifies distinct tumor- and stroma-specific subtypes of pancreatic ductal adenocarcinoma. Nature Genetics, 2015.

---

*Wiki last updated: November 2026. Analysis ongoing.*
