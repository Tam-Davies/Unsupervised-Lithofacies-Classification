# VSHALE Data Modelling and Lithology Classification

**Author:** Tamara Brakemi Davies Okpomu

**Data source:** Well log from Eli Wireline Services (Hays, Ness County, Kansas, USA). Example LAS in this folder: `1055867994.las`.

---

## Overview

This notebook implements a petrophysical and machine-learning workflow to derive shale volume (Vshale), perform quality-controlled preprocessing of well-log curves, explore the data with dimensionality reduction (PCA / t-SNE / UMAP), and produce unsupervised lithology groupings using K‑Means and DBSCAN.

The emphasis is on rigorous data QC (washout flagging and resistivity depinning + log-transform) before any ML step, and on running DBSCAN on a UMAP embedding rather than on raw standardized features.

---

## Workflow (as implemented in `lithology_classification_restructured.ipynb`)

1. Import libraries and load LAS data (`lasio`, `pandas`, `numpy`, `matplotlib`, `seaborn`).
2. Exploratory data analysis (descriptive stats, pairplots, histograms, and log tracks).
3. Calculate Gamma-Ray index and three Vshale estimates: Linear, Larionov (Tertiary), Larionov (Mesozoic).
4. Data QC & cleaning:
	- Borehole washout flagging (RHOB physical floor rather than a blind DPOR cutoff).
	- Depin saturated resistivity readings (e.g., values == `RES_PIN`) and log-transform resistivity.
	- Build a QC mask and form `df_clean` for downstream ML.
5. Preprocessing: standard scaling of features selected for clustering.
6. Dimensionality reduction: PCA (variance analysis), t-SNE, and UMAP (used for visualization and DBSCAN input).
7. Clustering optimization: K‑Means diagnostics (elbow, silhouette, DB, CH) and DBSCAN eps selection via k-distance elbow on the UMAP embedding.
8. Final clustering: PCA+KMeans, UMAP+KMeans, UMAP+DBSCAN (store labels back to the cleaned dataframe).
9. Petrophysical facies interpretation: mean log response per cluster and cross-method profile matching.
10. Cluster validation: a nine-check workflow (counts/noise, silhouette/eps diagnostics, ARI/NMI agreement, stability, depth continuity, etc.).

---

## Key implementation notes

- Key curves used: `GR`, `DPOR`, `CNPOR`, `RHOB`, `RILD`, `RILM`, `SP`, `PE`.
- Missing or pinned resistivity values are handled by nulling pinned readings (`RES_PIN` default 100000) and using `log10` of cleaned resistivity.
- Washout is flagged with a RHOB floor (e.g. `RHOB < 1.3`) and cross-checked via cross-curve consistency where possible.
- `DBSCAN` is applied on the UMAP embedding (`x_umap_direct`) and eps must be selected from a k-distance elbow computed on that embedding.
- `N_PCA_COMPONENTS` should be set from the PCA cumulative variance table (the notebook prints a cutoff recommendation around 90% cumulative variance).

---

## Cluster validation checklist (implemented in the notebook)

1. Cluster counts and percentages.
2. Noise percentage for DBSCAN.
3. Silhouette at high-eps end (sanity check vs degenerate high-eps results).
4. k-distance elbow with candidate eps values overlaid.
5. Agreement between methods (ARI / NMI).
6. Cluster stability under resampling (bootstrap ARI).
7. Depth continuity (blocky runs vs salt-and-pepper noise).
8. Petrophysical profile similarity across methods (profile matching / assignment).
9. Direct inspection of DBSCAN noise (`-1`) and small special clusters.

---

## How to run

1. Open and run `lithology_classification_restructured.ipynb` in this folder.
2. Install required packages (example `pip` list below):

```bash
pip install numpy pandas matplotlib seaborn lasio scikit-learn umap-learn scipy
```

3. Inspect the PCA cumulative variance output and set `N_PCA_COMPONENTS` accordingly.
4. Choose `FINAL_K` (K‑Means clusters) from the diagnostics, and choose `EPS_UMAP_DBSCAN` from the k-distance/silhouette diagnostics on the UMAP embedding.
5. Re-run the final clustering and validation cells to generate summary tables and plots.

---

## Outputs saved by the notebook

- `manifold_comparison_output.png` — a comparison image of PCA / t-SNE / UMAP projections.
- Cluster summary tables and diagnostic plots generated inline by the notebook.

---

## Notes and recommendations

- The washout flag and resistivity depinning thresholds are intentionally conservative and site-specific; review them if you apply the notebook to other wells.
- DBSCAN `eps` on a UMAP embedding is not directly comparable to `eps` on raw features — always compute the k-distance elbow on the embedding used.
- Treat any model that fails several validation checks as exploratory; refine QC thresholds or features before reporting final facies.

If you'd like, I can also generate a brief `requirements.txt` and add a short example runner script to reproduce the notebook results headlessly.
