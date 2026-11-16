---
name: clustering-report
description: Explore and compare clustering algorithms, select a defensible solution, and produce a one-page report. Use only when explicitly invoked by name or file path.
---

# Clustering report

Run only after an explicit invocation. Obtain the data path, observational unit, feature columns, identifier columns, optional interpretation-only labels, and output location from the invocation. Keep dataset-specific details and observed results out of this skill.

## Prepare the analysis

- Verify that rows represent observations and columns represent features; transpose only when needed. Check dimensions, numeric types, missing or nonfinite values, duplicate observations, constant features, and extreme values. Explain exclusions.
- Exclude identifiers and known labels from fitting, preprocessing decisions, tuning, and method selection. Do not inspect known labels until the final clustering is fixed, and never choose the cluster count from the number of known classes.
- Choose transformations and scaling from feature units and distributions. Avoid repeating transformations already applied to the data. Remove constant features and document any imputation. Check sensitivity to plausible scaling choices.
- For high-dimensional data, consider PCA to reduce noise. Choose retained dimensions using an expression-only rule such as a prespecified variance threshold, and check nearby choices. Embeddings alone are not clustering algorithms; distinguish fitting and display representations.
- Save seeds, code, versions, and tuning diagnostics separately.

## Compare and select

1. Before fitting, specify a modest, feasible candidate grid. Try at least three distinct algorithms: K-means, agglomerative hierarchical clustering, and spectral clustering. Replace failed algorithms so three distinct algorithms are evaluated.
2. Explore multiple cluster counts, normally 2 through min(8, floor(n/3)) for n observations; adapt for sample size and explain the range. Include multiple K-means initializations, appropriate hierarchical linkage choices (Ward requires Euclidean distances), and several spectral affinity settings. Check spectral graph connectivity. Reject degenerate fits and scrutinize tiny groups.
3. Compare candidate partitions using silhouette scores computed in the same prespecified feature representation and distance across methods. Do not compare silhouettes computed in different algorithm-specific embeddings. Inspect cluster sizes and optionally a second internal index. Keep all candidates' results in working diagnostics, not the report.
4. Assess stability with repeated subsampling, refitting preprocessing and clustering each time. Compare assignments on shared observations using a permutation-invariant measure such as adjusted Rand index. Summarize variability and record repetitions and sampling fraction. Seed agreement alone is insufficient.
5. Select using internal separation, resampling stability, and nondegenerate group sizes together. Prefer a simpler, stable solution when differences are small. Explain tradeoffs; do not claim a uniquely correct cluster count. If structure is weak, report the selected exploratory solution with that limitation. Freeze preprocessing, hyperparameters, cluster count, and assignments before inspecting known labels.

## Report and verify

Limit the generated analysis report to ONE printed page, including ALL text, figures, captions, and tables. Present clustering results from ONLY ONE selected method. Briefly name the other algorithms considered and describe the selection criteria, but do not show their partitions, plots, cluster summaries, or numerical result tables.

Include data dimensions, preprocessing, selected settings, cluster sizes, and quantitative selection evidence. Use a readable visual of the selected partition: for example, a PCA scatterplot colored by cluster with explained variance on its axes, or a carefully summarized heatmap. Note that projections can distort separation.

Interpret the main groups using feature patterns. Only after selection, optionally compare clusters with known labels using a small cross-tabulation or agreement statistic. Describe this as post-selection interpretation, not tuning or independent validation. Avoid causal, diagnostic, or biological claims unsupported by the data. Mention the most relevant limitations, including sample size, distance/scaling sensitivity, stability, or weak separation.

Verify that the report is readable, fits one printed page, and accurately reflects the selected clustering.
