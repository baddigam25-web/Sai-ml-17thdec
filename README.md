# Diabetes Classification with Random Forest and XGBoost

Two Jupyter notebooks, one co-written with ChatGPT and one with Claude, that clean a diabetes screening dataset of 776 patient records and train, tune and compare a Random Forest and an XGBoost classifier on it.

## What's in the repo

| File | Description |
|---|---|
| `24165068_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `24165068_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns to short snake_case names.
2. **Cleans** the data by parsing unit tags (mg/dL, mmHg, kg/m2), comma decimals and quoted numbers, treating missing markers, sentinel codes (-999, "zero"), impossible zeros and impossible ages as missing, mapping ten outcome-label variants to a binary target and removing 8 duplicate records, which leaves 768 unique patients.
3. **Explores** the data with plots of class balance, feature distributions, missing values and the correlation matrix.
4. **Trains** Random Forest and XGBoost inside a scikit-learn Pipeline (age-quartile median imputer, then model), so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with Optuna (40 random-sampler trials, 5-fold stratified cross-validation, Matthews Correlation Coefficient as the objective) and evaluates them at 80/20 and 60/40 train/test splits.
6. **Evaluates** the models with confusion matrices, ROC and precision-recall curves, learning curves per tree and per boosting round, split comparison, repeated cross-validation, feature importance and error analysis.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session (or select it when the upload box appears), then choose Runtime > Run all. Takes 2 to 4 minutes end to end.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run each notebook from top to bottom.

## Reproducibility

Random seeds are fixed at 67 in both notebooks and every split is stratified on the outcome label. Running either notebook from top to bottom reproduces the numbers reported in the accompanying write-up. Those numbers come from Google Colab, and each notebook prints the library versions it runs with, because Random Forest scores can shift slightly between scikit-learn versions.
