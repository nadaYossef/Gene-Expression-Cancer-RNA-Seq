# Gene Expression Clustering with RNA-Seq

This notebook compares dimensionality reduction and clustering methods on **801 samples with 20,531 gene-expression features**. It groups samples using expression values and compares the resulting clusters with five dataset labels: BRCA, KIRC, COAD, LUAD, and PRAD.

## Dataset

`data.csv` contains the expression matrix and `labels.csv` contains the sample labels. The data comes from the [UCI Gene Expression Cancer RNA-Seq dataset](https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq), a subset of The Cancer Genome Atlas. The feature names in the distributed matrix are anonymized identifiers.

## Analysis workflow

1. Read the expression and label matrices and remove constant features.
2. Transform expression values and scale them for the dimensionality reduction methods. Non-negative matrix factorization uses non-negative inputs.
3. Compare Truncated SVD, Kernel PCA, NMF, and multidimensional scaling (MDS).
4. Cluster the projections and compare cluster structure using silhouette score and agreement with the dataset labels using adjusted Rand index (ARI).
5. Explore the effects of cluster count and MDS settings. Use a separate Random Forest fit to rank expression features for exploratory interpretation.

## Results

![Clustering scores by projection](clustering-comparison.svg)

| Projection | Silhouette | Adjusted Rand index |
| --- | ---: | ---: |
| Truncated SVD | 0.2291 | **0.7927** |
| Kernel PCA | 0.1893 | 0.6284 |
| NMF | 0.0945 | 0.1286 |
| MDS | **0.4055** | 0.6066 |

SVD gave the closest agreement with the provided labels. MDS produced the clearest separation by silhouette score. Silhouette measures cohesion and separation in the projected feature space, while ARI compares the cluster assignments to the labeled groups. The metrics answer different questions and can favor different projections.

The notebook also includes an SVD explained-variance plot, MDS projections, clustering diagnostics, and expression distributions for exploratory feature rankings.

## Run locally

```bash
git lfs install
git clone https://github.com/nadaYossef/Gene-Expression-Cancer-RNA-Seq.git
cd Gene-Expression-Cancer-RNA-Seq
git lfs pull
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
jupyter lab
```

Open `gene-expression-cancer-unsupervised-detection (2).ipynb`. In the data-loading cell, replace the Kaggle paths with `data.csv` and `labels.csv`, then restart the kernel and run all cells. On Windows, activate with `.venv\Scripts\Activate.ps1`. If `data.csv` starts with a Git LFS pointer header, run `git lfs pull` before opening the notebook.

## Interpretation and limitations

Clustering and feature rankings are exploratory results on the available samples. There is no independent cohort in this workflow. Anonymized feature rankings and class separation do not establish biological causality, diagnostic utility, or biomarker validity. MDS can also become expensive as sample counts increase.
