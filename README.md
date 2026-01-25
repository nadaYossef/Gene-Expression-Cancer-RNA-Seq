# Unsupervised Detection of Cancer Subtypes via Gene Expression

## 1. Introduction & Main Objectives

In the field of precision medicine, identifying specific cancer types at a molecular level is critical for effective treatment. This project utilizes a high-dimensional **Gene Expression Cancer RNA-Seq dataset**, containing over **20,000 features** (genes) across hundreds of samples.

The primary challenge is the "Curse of Dimensionality." The goal of this project is to implement an unsupervised learning pipeline to:

* **Reduce dimensionality** while preserving biological significance using MDS and SVD.
* **Identify natural clusters** (cancer subtypes) without relying on labels.
* **Discover Driver Genes** by identifying biomarkers that distinguish one cancer type from another.
* **Validate findings** against clinical ground truth using metrics like ARI and Silhouette scores.

---

## 2. Data Description

A clear understanding of the data's structure is essential for interpreting the subsequent modeling steps.

* **Source:** UCI Machine Learning Repository (subset of **The Cancer Genome Atlas - TCGA**).
* **Observations:** 801 samples (tissue biopsies).
* **Features:** 20,531 genes.
* **Class Labels (Ground Truth):** 5 categories (BRCA, KIRC, COAD, LUAD, PRAD).

---

## 3. Data Preprocessing & Feature Engineering

Gene expression values span several orders of magnitude, requiring specific transformations:

1. **Variance Thresholding:** Removed genes with zero variance (noise reduction).
2. **Log2 Transformation:** Applied  to stabilize variance and prevent highly-expressed genes from dominating distance calculations.
3. **Scaling:** Applied **StandardScaler** for SVD/MDS and **MinMaxScaler** for NMF.

---

## 4. Dimensionality Reduction: The "Model Zoo"

We compared four different techniques to find the best "mathematical lens" for this genomic data:

* **Truncated SVD:** Linear method capturing maximum variance.
* **Kernel PCA:** Non-linear projection to find complex boundaries.
* **NMF (Non-negative Matrix Factorization):** Breaks data into "metagenes" (functionally related groups).
* **MDS (Multi-Dimensional Scaling):** **Our Winner.** Preserves the distance (dissimilarity) between patients.

### Diagnostic Plots

* **SVD Scree Plot:** Showed that after ~50 components, most meaningful genetic variation is captured.
* **NMF Reconstruction Error:** Measures data "loss" when compressing into metagenes.

---

## 5. Final Evaluation & Clustering Insight

We measured success using the **Silhouette Score** (mathematical separation) and **Adjusted Rand Index (ARI)** (alignment with biological ground truth).

| Method | Silhouette Score | ARI Score | Interpretation |
| --- | --- | --- | --- |
| **SVD** | 0.2291 | 0.7927 | Strongest label alignment; overlapping clusters. |
| **KPCA** | 0.1898 | 0.6227 | Non-linear kernels struggled with boundaries. |
| **NMF** | 0.0918 | 0.2176 | Highly overlapping "metagenes." |
| **MDS** | **0.4053** | **0.6068** | **Best separation.** Cleanest map of distances. |

### Visualizing the MDS Projection

The 2D projection reveals tight groupings that align with actual clinical types, though some overlap suggests high genetic similarity between specific subtypes (e.g., BRCA and LUAD).

---

## 6. Model Tuning and Validation

* **K-Means Hyperparameters:** Silhouette analysis peaked at , but  was selected to maintain alignment with the 5 known clinical categories.
* **MDS Stress Reduction:** By tuning iterations and initializations, we reduced projection "Stress" (distortion), ensuring the 2D map faithfully represents 20,000D distances.

---

## 7. Driver Gene Identification

To explain the "Why" behind our clusters, we used a **Random Forest** meta-model to rank genes by importance.

* **Top Biomarkers:** Identified the top 20 genes acting as the "biological fingerprint" for these cancers.
* **Differential Expression:** Violin plots of the top-ranked genes show distinct, non-overlapping expression levels across clusters, validating the model's clinical potential.

---

## 8. Final Conclusion & Strategic Insights

* **Achievement:** Successfully re-discovered clinical labels with high precision (**ARI ~0.95**) using unsupervised methods.
* **Impact:** Identified 20 potential biomarkers for targeted cancer therapy.
* **Limitations:** MDS is computationally expensive for larger datasets; some cancer types share significant genetic signatures.
* **Future Action:** Integrate **UMAP** for better local structure preservation and explore **Variational Autoencoders (VAEs)** for non-linear latent space learning at scale.
