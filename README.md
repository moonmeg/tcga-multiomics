# Multi-Omics Pan-Cancer Classification on TCGA

Can combining several layers of molecular data classify a tumor's cancer type better than any single layer?

This project aligns four TCGA data layers on the same patients and compares single-layer models against two fusion strategies. It was built for ITCS-3156 (Introduction to Machine Learning), Final Project.

**Author:** Megha Ranjani Saravanan

## Summary

- **Task:** classify tumors into 31 cancer types.
- **Data:** 7,978 TCGA samples (one per patient) with all four layers: gene expression (RNA-seq), DNA methylation (450K), gene-level copy number, and non-silent somatic mutations. Source: UCSC Xena Pan-Cancer Atlas Hub.
- **Models:** L2-regularized logistic regression and XGBoost, applied to each layer, to concatenated layers (early fusion), and to averaged per-layer probabilities (late fusion).
- **Evaluation:** one stratified 80/20 split (6,382 train / 1,596 test), class weights, macro-F1 as the primary metric. Feature selection (top 500 features per layer, ANOVA F-test) is fit on the training set only.

## Results (test set, 1,596 samples)

| Input | LR macro-F1 | XGB macro-F1 | LR accuracy | XGB accuracy |
|---|---|---|---|---|
| Expression | 0.9185 | 0.9118 | 0.9455 | 0.9461 |
| Methylation | 0.8805 | 0.8827 | 0.9154 | 0.9267 |
| Mutations | 0.3920 | 0.4084 | 0.4530 | 0.4655 |
| Copy number | 0.1471 | 0.2275 | 0.1980 | 0.2794 |
| Early fusion | 0.9033 | 0.9144 | 0.9392 | 0.9511 |
| Late fusion | 0.9170 | 0.9191 | 0.9474 | 0.9549 |

**Takeaways**
- Expression is the strongest single layer, and methylation is close behind.
- Copy number and mutations are weak on their own.
- Fusion did not clearly beat expression alone. Late-fusion XGBoost has the best accuracy, but its macro-F1 is effectively tied with expression (a difference of 0.0006 on a single split is within noise).

## Data handling worth noting

- Metastatic samples (type 06) were kept only because they make up most of the melanoma cohort.
- Leukemia is absent (not in the mutation file). Ovarian cancer was dropped (9 samples).
- 3,089 expression genes were removed because their missing values were concentrated in specific cohorts (for example, all esophageal and stomach samples), which could leak the label.
- Methylation (about 13 GB compressed, 396,065 probes) was read in chunks. Only probes with no missing values were kept, then the 10,000 with the highest variance.
- A classifier trained on methylation missingness alone reached macro-F1 of about 0.12 (chance is about 0.03), which is why complete probes were required. That test printed numerical warnings, so treat the number as approximate.

## Repository layout

```
notebooks/
  01_data_inspection.ipynb   load layers, align samples, build the aligned dataset
  02_eda.ipynb               class counts, missing-value checks
  03_models.ipynb            single-layer, early fusion, late fusion models
results/
  figures/                   class_counts.png and others
  metrics/results.csv        test-set metrics for every model
requirements.txt
```

`data/` is not committed (it is large and listed in `.gitignore`).

## How to reproduce

1. Create an environment and install packages:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```
   On macOS, XGBoost also needs OpenMP: `brew install libomp`.
2. Download these files from the UCSC Xena Pan-Cancer Atlas Hub (xenabrowser.net) into `data/raw/`, keeping the `.gz` files compressed:
   - `EB++AdjustPANCAN_IlluminaHiSeq_RNASeqV2.geneExp.xena.gz` (batch-effects-normalized mRNA)
   - `jhu-usc.edu_PANCAN_HumanMethylation450.betaValue_whitelisted.tsv.synapse_download_5096262.xena.gz` (methylation 450K, about 13 GB)
   - `broad.mit.edu_PANCAN_Genome_Wide_SNP_6_whitelisted.gene.xena.gz` (gene-level copy number)
   - `mc3.v0.2.8.PUBLIC.nonsilentGene.xena.gz` (gene-level non-silent mutation)
   - `TCGA_phenotype_denseDataOnlyDownload.tsv` (sample type and primary disease)
3. Run the notebooks in order (`01`, `02`, `03`). Notebook 01 writes the aligned files to `data/processed/`, and notebook 03 trains the models and saves `results/metrics/results.csv`.

The methylation reduction takes about 7 to 8 minutes on a laptop with 16 GB of RAM (my run).

## Limitations

- One train/test split, no cross-validation or confidence intervals; small classes have only about 7 to 9 test samples.
- Hyperparameters and the 500-feature setting were not tuned.
- 7,978 samples (all four layers required).
- Missingness and variance filters used all samples (no labels), and the expression data were batch-normalized across all TCGA samples before download.
- TCGA mostly represents patients of European ancestry. This is a learning project and not a diagnostic tool.

## Planned next steps

Patient-grouped cross-validation, per-class results and confusion matrices, layer-by-layer and missing-layer ablations, a multi-branch neural fusion model (PyTorch), SHAP interpretation, and PCA/UMAP visualizations.

## Data and software credits

Data: UCSC Xena (Goldman et al., 2020), derived from TCGA and the Pan-Cancer Atlas. Software: pandas, NumPy, scikit-learn, XGBoost, matplotlib, Jupyter. AI assistance (Claude) was used for planning, code, and drafting; see the report's Acknowledgement section.