# DS 3001 Semester Project

## Project information

- **Project title:** Predicting Patient Satisfaction at U.S. Hospitals
- **Team members:** Emma Chung, Kevin Sun, Anastacia Oliynyk
- **Repository URL:** https://github.com/emmchung/Patient-Hospital-Satisfaction
- **Research question:** How well do hospital characteristics, size, clinical outcomes, care processes, emergency-department operations, and Medicare spending (individually and in combination) predict overall patient satisfaction at U.S. hospitals?
- **Current status:** Data preparation, exploration, modeling, and test-set evaluation are complete in the notebook. The written report (`final_report.docx`) is pending.

## Repository structure

```text
.
├── README.md
├── notebook.ipynb          # main analysis
├── final_report.docx       # course report template (not yet filled in)
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md           # which CMS files to download and how they are used
│   ├── source_manifest.json
│   └── [six local CSV files, excluded from Git]
└── results/
    ├── README.md           # what each summary table contains
    └── *.csv               # aggregate exploration tables
```

The layout follows the [DS 3001 project template](https://github.com/sds3001/project_template).

## Target and predictors

**Target:** the HCAHPS *overall hospital rating, linear mean score* (`H_HSP_RATING_LINEAR_SCORE`), a 0–100, patient-mix-adjusted score per hospital.

**Predictors:** 12 predictors in 6 groups:

| Group | Predictors | Source file |
|---|---|---|
| Hospital profile | Hospital type, ownership (4 groups), state | General Information |
| Size & teaching | Beds (log10), urban/rural, medical-school affiliation | Provider of Services |
| Clinical outcomes | Hospital-wide mortality (`Hybrid_HWM`), patient-safety composite (`PSI_90`) | Complications and Deaths |
| Care processes | Sepsis care compliance (`SEP_1`), concurrent opioid prescribing | Timely and Effective Care |
| ED operations | Median ED time (`OP_18b`) | Timely and Effective Care |
| Spending | Medicare spending per patient (`MSPB-1`) | Medicare Spending |

Other HCAHPS survey questions and the CMS overall star rating are deliberately excluded, because they are partly built from the same survey as the target. The notebook section *"How the 12 predictors were chosen"* explains the redesign from the original 8 predictors. In 5-fold cross-validation on the training set, the 12 predictors explained about 40% of the variation in satisfaction (R² ≈ 0.40), versus 0.28 for the original 8.

## Sample

Of 5,435 hospitals in General Information, 3,181 have a numeric satisfaction score. Children's, psychiatric, cancer and long-term hospitals have none, and only 25% of Critical Access Hospitals have one. These 3,181 are split 80/20 (seed 42) into **2,544 training** and **637 test** hospitals. All exploration uses the training set only; the test set is reserved for a single final evaluation. Missing predictor values (766 scored hospitals have at least one) will be filled inside each model's cross-validation folds: numeric predictors get the training median plus a "was missing" flag, and categorical predictors get a `"Missing"` category.

## Exploration findings (training set)

- **Scores are tightly bunched:** mean 87.8, SD 3.6, range 71–97. Models must be judged against a predict-the-average baseline.
- **Size is the strongest numeric signal:** bigger hospitals score lower (log beds r = −0.39). Critical Access Hospitals average 91.2 vs. 87.2 for regular acute-care hospitals; rural hospitals average 88.9 vs. 87.5 for urban.
- **State matters:** state averages range from 85.7 (NY) to 90.3 (WI).
- **Clinical outcomes barely relate to satisfaction** (mortality r = −0.08, PSI 90 r = −0.09). Spending (r = −0.30), ED time (r = −0.23), sepsis care (r = +0.21) and opioid prescribing (r = +0.20) show weak links.
- **Size overlaps with other predictors** (e.g., beds vs. ED time r = 0.53), so the models must test whether each group adds information *beyond* size.
- **Missing data is informative:** hospitals that don't report a measure are mostly small, and they score about 3–4 points higher.

All of these are associations, not causes. Full tables are in [`results/`](results/README.md).

## Model results

Three models were compared with 5-fold cross-validation on the training set: a predict-the-average baseline, ridge regression, and boosted trees (tuned by grid search). Boosted trees did best and were evaluated **once** on the 637 held-out test hospitals:

| Model | Test MAE (points) | Test R² |
|---|---:|---:|
| Baseline (predict the average) | 2.78 | 0.00 |
| Ridge regression | 2.13 | 0.43 |
| **Boosted trees** (chosen by CV) | **2.09** | **0.42** |

**Answer to the research question:** the 12 predictors explain about **42%** of the variation in satisfaction on unseen hospitals. Most of the signal comes from **hospital profile** (type, ownership, state) and **size**: bed count is by far the most important predictor. Clinical-outcome and care-process measures look predictive alone (CV R² 0.17 and 0.13), but almost all of that comes from *which hospitals don't report them* (mostly small hospitals). Among hospitals that do report them, their values explain only 0.01–0.02. Spending's values carry a modest signal (0.06), and ED time adds almost nothing beyond size. **Patient experience appears largely separate from clinical quality.**

A sensitivity check shows that adding the survey response rate would raise CV R² from 0.43 to 0.51. It is excluded from the main model because it is plausibly a result of satisfaction rather than a hospital characteristic.

## Getting started

Use Python 3.9 or later. Download the six CSVs as described in [`data/README.md`](data/README.md), then:

```sh
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m jupyterlab notebook.ipynb
```

Select the environment's kernel and run all cells top to bottom. The notebook includes an AI-use disclosure at the end.

## Before submission

- Fill in `final_report.docx` without changing its layout or filename, linking to this repository, the notebook, and the data instructions.
- Restart the kernel and run all cells before submitting.
