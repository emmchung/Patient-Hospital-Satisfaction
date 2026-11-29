# Results

Summary tables written by `notebook.ipynb` (section 4, "Explore data"). All are computed on the **training set only** (2,544 hospitals) and contain aggregate values, not hospital-level data. They are descriptive: they show associations, not predictive performance or causes.

| File | Contents |
|---|---|
| `numeric_predictor_correlations.csv` | For each numeric predictor: hospitals with data, Pearson r, Spearman ρ, and a strength label (negligible < 0.1 ≤ weak < 0.3 ≤ moderate) |
| `predictor_correlation_matrix.csv` | Pearson correlations among the satisfaction score and all numeric predictors (pairwise-complete) |
| `category_summaries.csv` | Hospital count, mean and median satisfaction per category of hospital type, ownership, urban/rural, and teaching status |
| `state_means.csv` | Hospital count and mean satisfaction for states with ≥ 10 training hospitals |
| `missingness_summary.csv` | % missing per predictor and mean satisfaction for hospitals that do vs. don't report it |
| `group_coverage.csv` | How many training hospitals have every predictor in each of the 6 predictor groups |

Model results (cross-validation and the final test-set evaluation) will be added once the modeling sections are complete.
