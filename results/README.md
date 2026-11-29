# Results

Summary tables written by `notebook.ipynb`. All contain aggregate values, not hospital-level data.

## Exploration (section 4; training set only, descriptive)

| File | Contents |
|---|---|
| `numeric_predictor_correlations.csv` | For each numeric predictor: hospitals with data, Pearson r, Spearman ρ, and a strength label (negligible < 0.1 ≤ weak < 0.3 ≤ moderate) |
| `predictor_correlation_matrix.csv` | Pearson correlations among the satisfaction score and all numeric predictors (pairwise-complete) |
| `category_summaries.csv` | Hospital count, mean and median satisfaction per category of hospital type, ownership, urban/rural, and teaching status |
| `state_means.csv` | Hospital count and mean satisfaction for states with ≥ 10 training hospitals |
| `missingness_summary.csv` | % missing per predictor and mean satisfaction for hospitals that do vs. don't report it |
| `group_coverage.csv` | How many training hospitals have every predictor in each of the 6 predictor groups |

## Models (sections 5–6)

| File | Contents |
|---|---|
| `model_comparison_cv.csv` | 5-fold CV MAE, RMSE, R² (mean and SD across folds) for baseline, ridge regression, boosted trees (training set) |
| `group_comparison_cv.csv` | Per predictor group, CV R² for: alone, gain on top of size, lost when removed from all 12, values only (hospitals reporting the group), missing flags only |
| `test_results.csv` | MAE, RMSE, R² on the 637 held-out test hospitals for each model; `chosen by CV` marks the model selected before testing |
| `permutation_importance_groups.csv` | Drop in test-set R² when each predictor group is shuffled (30 repeats; mean and SD) |
| `permutation_importance_predictors.csv` | Same, for each individual predictor |
| `sensitivity_response_rate.csv` | CV MAE and R² with and without the survey response rate added (training set) |
