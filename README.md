# Random Forest Classification of Cell-of-Origin Subtypes in Diffuse Large B-Cell Lymphoma
Analysis report complete with code has been uploaded as RandomForest_DLBCL.pdf in this repository

## Introduction

Diffuse large B-cell lymphoma (DLBCL) is the most common aggressive B-cell malignancy in adults, representing approximately 30–40% of all non-Hodgkin lymphomas worldwide. Despite its unified histological appearance, DLBCL is a biologically heterogeneous disease with marked variability in treatment response and long-term survival. A principal source of this heterogeneity lies in the transcriptional identity of the malignant B cell at transformation — the **cell-of-origin (COO)**.

Gene-expression profiling separates DLBCL into two prognostically distinct COO subtypes: **germinal centre B-cell-like (GCB)** and **activated B-cell-like (ABC)**, first identified by Alizadeh et al. (2000) and formalised as a Bayes-rule classifier by Wright et al. (2003). Under CHOP-based chemotherapy, ABC-DLBCL has historically been associated with poorer survival than GCB-DLBCL, and COO subtype has been shown to retain independent prognostic value even after the introduction of rituximab (Xu et al., 2015). Accurate COO assignment is therefore clinically informative for both risk stratification and targeted-therapy selection.

This analysis uses two independent DLBCL gene-expression cohorts to build and validate a **random forest classifier** for COO subtype. **Cohort 2** (n = 350; 167 ABC, 183 GCB) is the classified subset of the Lenz et al. (2008) DLBCL series (GEO: GSE10846) — the same training cohort used by Xu et al. (2015) to derive the LIMD1–MYBL1 two-gene COO index — and is split 70/30 for training and held-out testing. **Cohort 1** (n = 798; 255 ABC, 543 GCB) is consistent in scale and feature space with the multi-cohort DLBCL series analysed by Care et al. (2013), and serves here as an independent external validation set.

The model is tuned for out-of-bag (OOB) error and recursively reduced to the smallest gene panel that preserves classification performance. This draws on the parsimony principle established by the DAC classifier of Care et al. (2013), which demonstrated that COO classification rests on a small core of differentially expressed genes rather than a high-dimensional signature, and is further supported by the two-gene LIMD1–MYBL1 index of Xu et al. (2015), which preserved 81–89% accuracy with just two features.

---

## Repository Structure

```
.
├── data/
│   ├── cohort1/          # External validation cohort (n = 798)
│   └── cohort2/          # Training/testing cohort (n = 350; GEO: GSE10846)
├── notebooks/
│   └── DLBCL_COO_Classifier.Rmd   # Main analysis notebook
├── outputs/
│   ├── figures/          # ROC curves, OOB error plots, feature importance
│   └── tables/           # Model performance metrics
├── README.md
└── references.bib
```

---

## Analysis Overview

The notebook is structured across four questions:

| Section | Description |
|---------|-------------|
| **Q1** | Baseline random forest model — hyperparameter tuning (ntree, mtry), OOB error, Type I/II errors, ROC curve |
| **Q2** | Reduced-feature modelling using top-ranked genes by importance |
| **Q3** | Recursive feature elimination (RFE) to identify the minimal gene panel |
| **Q4** | External validation of the final model in Cohort 1 |

---

## Data

| Cohort | n | ABC | GCB | Role | Source |
|--------|---|-----|-----|------|--------|
| Cohort 2 | 350 | 167 | 183 | Training / held-out test (70/30) | Lenz et al. (2008); GEO: GSE10846 |
| Cohort 1 | 798 | 255 | 543 | Independent external validation | Care et al. (2013) |

---

## Requirements

All analysis is performed in **R**. The following packages are required:

```r
install.packages(c(
  "randomForest",
  "caret",
  "pROC",
  "ggplot2",
  "dplyr",
  "tidyr",
  "knitr",
  "kableExtra"
))
```

To render the notebook:

```r
rmarkdown::render("notebooks/DLBCL_COO_Classifier.Rmd")
```

---

## References

- Alizadeh, A.A. et al. (2000). Distinct types of diffuse large B-cell lymphoma identified by gene expression profiling. *Nature*, 403, 503–511.
- Care, M.A. et al. (2013). A microarray-based classifier for the identification of cell-of-origin subtypes of diffuse large B-cell lymphoma. *Haematologica*, 98(4), 579–587.
- Lenz, G. et al. (2008). Stromal gene signatures in large-B-cell lymphomas. *New England Journal of Medicine*, 359, 2313–2323.
- Wright, G. et al. (2003). A gene expression-based method to diagnose clinically distinct subgroups of diffuse large B cell lymphoma. *PNAS*, 100(17), 9991–9996.
- Xu, P.P. et al. (2015). A two-gene model using LIMD1 and MYBL1 predicts cell-of-origin of DLBCL. *Leukemia*, 29, 316–323.

---

## License

This repository is for academic and educational purposes. Please cite the original data sources (GEO: GSE10846) and referenced publications when using or adapting this work.
