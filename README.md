# K-means Clustering: Palmer Penguins Morphology Analysis

## Overview

This project applies **K-means clustering** to the Palmer Penguins dataset to discover
natural groupings in penguin body measurements without using species labels, then
evaluates whether the discovered clusters correspond to known species, body-size
differences, or sexual dimorphism.

## Dataset

`penguins.csv` contains 344 observations of penguins from three islands in the Palmer
Archipelago, Antarctica, with the following columns:

| Column | Type | Description |
|---|---|---|
| `species` | categorical | Adelie, Chinstrap, or Gentoo |
| `island` | categorical | Torgersen, Biscoe, or Dream |
| `bill_length_mm` | numeric | Bill length in mm |
| `bill_depth_mm` | numeric | Bill depth in mm |
| `flipper_length_mm` | numeric | Flipper length in mm |
| `body_mass_g` | numeric | Body mass in grams |
| `sex` | categorical | male / female |

After dropping 11 rows with missing values (mostly missing `sex`, plus a handful of
missing morphology values), **333 rows** remain for analysis.

## Preprocessing Choices

- **Categorical columns dropped from model input**: `species`, `island`, and `sex` are
  excluded from the clustering features. `species` is retained separately for
  *post-hoc* comparison only — it is never seen by the K-means algorithm.
- **Rows with missing values removed**: K-means cannot handle NaNs, and the missing
  data here (~3% of rows) is small enough that dropping is preferable to imputing,
  which could distort distance-based measurements.
- **StandardScaler applied to all four numeric features** (`bill_length_mm`,
  `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`). This is critical because
  `body_mass_g` (~2700–6300) is on a vastly different scale than the millimeter-based
  bill and flipper measurements (~15–230). Without scaling, body mass would dominate
  Euclidean distance calculations and effectively become the only feature that matters.
  After scaling, every feature has mean 0 and standard deviation 1, so the clustering
  reflects each penguin's overall *shape profile* rather than being skewed by units.

## Choosing k

Two validation approaches were used across k = 1–10 (Elbow) and k = 2–10 (Silhouette):

| k | SSE (Inertia) | Silhouette Score |
|---|---|---|
| 2 | 552.7 | **0.531** |
| 3 | 370.8 | 0.446 |
| 4 | 293.9 | 0.398 |
| 5 | 228.5 | 0.374 |
| 6 | 200.3 | 0.364 |

- **Elbow Method**: SSE drops sharply from k=1→2 and again from k=2→3, then flattens —
  suggesting a bend around k=2–3.
- **Silhouette Method**: k=2 produces the highest score (0.531), with k=3 as the
  next-best (0.446).

### Selected k = 3

While k=2 is the most *statistically separable* solution (it captures the dominant
overall-size split — essentially Gentoo vs. everything else), **k=3 was selected as the
primary model** because:

1. It matches the known number of species (Adelie, Chinstrap, Gentoo), making the
   results directly interpretable and comparable to ground truth.
2. Its silhouette score (0.446) is still solidly positive — indicating reasonably
   cohesive, well-separated clusters — and represents a meaningful "next step" after
   the dominant 2-way split.
3. The drop from k=2 to k=3's silhouette score is explained biologically (see below),
   not by k=3 being a poor clustering choice.

Both k=2 and k=3 results are discussed in the notebook for completeness.

## Key Clustering Insights (k = 3)

Comparing the unsupervised clusters to true species labels:

| Cluster | Adelie | Chinstrap | Gentoo |
|---|---|---|---|
| 0 | 124 | 5 | 0 |
| 1 | 0 | 0 | 119 |
| 2 | 22 | 63 | 0 |

- **Gentoo penguins form a near-perfect, isolated cluster (Cluster 1)** — their larger
  body mass, longer flippers, and shallower bills make them morphologically distinct
  from the other two species, and K-means separates them cleanly.
- **Adelie and Chinstrap penguins overlap considerably** in body size and flipper
  length. K-means mostly separates them (Cluster 0 ≈ Adelie, Cluster 2 ≈ Chinstrap),
  but with meaningful cross-over (22 Adelie in the Chinstrap-dominant cluster, 5
  Chinstrap in the Adelie-dominant cluster), because their main distinguishing feature —
  bill shape — is more subtle than the size gap that separates Gentoo from the rest.
- **Sexual dimorphism** (males larger than females across all species) adds within-
  species spread along the same size axis that separates species, which is part of why
  the k=2 solution (driven primarily by overall size) scores higher on silhouette than
  the species-aligned k=3 solution.
- The cluster centroids, when inverse-transformed to original units, show a clear
  progression: Cluster 0 (Adelie-like) has the shortest flippers and lowest body mass
  but relatively deep bills; Cluster 1 (Gentoo) has the longest flippers, highest body
  mass, and shallowest bills; Cluster 2 (Chinstrap-leaning) sits in between on size but
  has the longest bills.

## Limitations

- K-means assumes roughly spherical, equally-sized clusters in the scaled feature
  space — penguin morphology groups are elliptical and unevenly sized/dense, which
  likely contributes to the Adelie/Chinstrap overlap.
- Feature selection drives the result: using only bill and body-size measurements
  means the clustering reflects overall size and bill shape; including encoded `sex`
  or `island` could shift cluster boundaries.
- Dropping 11 rows with missing data (3.2% of the dataset) slightly reduces sample
  size, with a small risk of bias if missingness isn't random.
- Heuristic k-selection methods (Elbow, Silhouette) can disagree (k=2 vs. k=3 here),
  and the "right" answer depends on the analytical goal.

## Potential Next Steps

- Try **Gaussian Mixture Models** to allow elliptical, unequal-variance clusters.
- Explicitly fit and visualize the **k=2** solution to highlight the dominant
  size-based split vs. the species-based k=3 split.
- Apply **PCA** to visualize all four features' contributions in 2D.
- Include `sex` (encoded) as a feature, or cluster within each sex separately, to
  isolate species signal from dimorphism.
- Use **hierarchical clustering** with a dendrogram to explore nested species/sex
  structure.

## Files

- `kmeans_penguins.ipynb` — Jupyter notebook with all preprocessing, Elbow plot,
  Silhouette plot, cluster scatterplots, centroid analysis, and discussion (all cells
  executed).
- `penguins.csv` — source dataset.
- `README.md` — this file.
