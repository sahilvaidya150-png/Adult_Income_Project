# 📊 Adult Income Analysis and Classification

An end-to-end data-science project using the UCI Adult dataset to explore income-category patterns and compare binary classification models.

> This is an educational analysis of a historical dataset. Associations are not causal, and the model is not intended for employment, lending, or individual eligibility decisions.

## Questions explored

- How are the two income categories distributed?
- How do age, education, occupation, and weekly working hours vary across the categories?
- How do standard classifiers perform on a stratified holdout set?

## Dataset

- Source: [UCI Machine Learning Repository — Adult](https://archive.ics.uci.edu/dataset/2/adult)
- Repository artifact: `data/clean_income_data.csv`
- Original input: 48,842 rows × 15 columns
- After removing 53 exact duplicates: 48,789 rows
- Target: `50K or Less` / `Above 50K`

The checked-in CSV is a preprocessed derivative. Some unknown values were mode-imputed before the current notebooks, so original missingness cannot be reconstructed from this artifact.

## Workflow

1. Load and audit the supplied data.
2. Standardize column names and text values.
3. Check duplicates, missing values, and target labels.
4. Explore income distribution and relationships with selected features.
5. Split data using a stratified 80/20 holdout.
6. Fit preprocessing inside scikit-learn pipelines.
7. Compare Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting.
8. Evaluate using accuracy, precision, recall, F1, ROC-AUC, confusion matrix, and ROC curves.

## Results

The current notebook reports the following holdout ROC-AUC values:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Gradient Boosting | 0.8702 | 0.7919 | 0.6207 | 0.6959 | **0.9238** |
| Logistic Regression | 0.8521 | 0.7312 | 0.6045 | 0.6618 | 0.9069 |
| Random Forest | 0.8551 | 0.7264 | 0.6331 | 0.6766 | 0.9053 |
| Decision Tree | 0.8199 | 0.6214 | 0.6344 | 0.6278 | 0.7563 |

These are single-holdout results, not cross-validation estimates. Re-run the notebooks to reproduce them.

## Repository contents

- `data/` — cleaned dataset and provenance notes
- `notebooks/` — EDA and classification notebooks
- `images/` — exported charts
- `reports/` — model comparison and supporting analysis
- `requirements.txt` — Python dependencies

## Run locally

```bash
git clone https://github.com/sahilvaidya150-png/Adult_Income_Project.git
cd Adult_Income_Project
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install and launch:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Run `notebooks/adult_income_analysis.ipynb` and `notebooks/adult_income_classification.ipynb` from top to bottom.

## Limitations and responsible use

- Historical dataset; results may not generalize to current populations.
- Dataset preprocessing limits reconstruction of original missingness.
- One holdout split is not a robust estimate of generalization.
- Race and sex appear among the source features; subgroup fairness analysis is essential before any sensitive application.
- No model should be used to make consequential decisions about individuals based on this exercise.

## Future work

- Add stratified cross-validation and confidence intervals.
- Add calibration and threshold analysis.
- Perform subgroup error/fairness audits.
- Document dataset license and exact dependency versions.
- Add a compact project-results report.

## Author

**Sahil Vaidya** · [GitHub](https://github.com/sahilvaidya150-png)
