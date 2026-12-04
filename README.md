# SWYNEX Baseline Model

Task 3 of the SWYNEX Technologies internship: build a baseline model, evaluate it with suitable metrics and discuss its limitations.

This project continues Task 1 (data preparation) and Task 2 (exploratory data analysis) on the **Palmer Penguins** dataset (Gorman, Williams & Fraser, 2014, *PLoS ONE* 9(3): e90081, CC0).

## Problem

Predict the **species** of a penguin (Adelie, Chinstrap or Gentoo) from four body measurements: bill length, bill depth, flipper length and body mass.

- `island` is not used. Task 2 showed it is closely tied to species, so it would let the model learn the place instead of the animal.
- `sex` is not used. It does not identify species and some values are unknown.

## Method

| Step | Detail |
|---|---|
| Split | 80% training, 20% test, stratified by species, random seed 42 |
| Models compared | Majority-class guess, logistic regression (the baseline), decision tree (depth 3) |
| Model selection | Repeated stratified 5-fold cross-validation (3 repeats) on the training set only |
| Final evaluation | One evaluation of the baseline on the test set |
| Scaling | Done inside the pipeline, so no information leaks from validation data |

## Metrics

The species are not equally common, so accuracy alone can hide weak results on the smaller group.

- **Macro F1** (main metric): every species counts equally
- **Balanced accuracy:** average recall per species
- **Accuracy:** reference
- **Per-species precision and recall** and the **confusion matrix:** show where mistakes happen
- **Bootstrap 95% interval** on the test score: shows how uncertain the result is on a small test set

## Contents

SWYNEX-Baseline-Model/
├── baseline_model.ipynb        Notebook with the full workflow, results and discussion
├── requirements.txt            Python packages needed
├── README.md
├── data/processed/penguins_clean.csv    Cleaned data from Task 1
├── figures/                    5 charts (PNG)
└── tables/                     7 result tables (CSV)

The exact scores are in the notebook and in `tables/`.

## Limitations (summary)

1. Small dataset and a small test set, so the score has a wide uncertainty range.
2. The problem is easy because the species are well separated, so a high score says little about harder problems.
3. One study, one region: no check on other colonies, years or measurement methods.
4. Only three species: the model cannot answer "unknown".
5. Task 1 filled a few gaps using the species median, which can make the data look slightly more separable than it is.
6. Island and sex were left out on purpose, and their added value was not tested.
7. Correlated features make individual coefficients hard to interpret.
8. The baseline is untuned, and the test score comes from a single split.

The full discussion and next steps are in sections 9 and 10 of the notebook.

## How to run

pip install -r requirements.txt


Open `baseline_model.ipynb` in Jupyter or Google Colab and choose **Run all**. An internet connection is needed only if the cleaned file is not already in `data/processed/`.
