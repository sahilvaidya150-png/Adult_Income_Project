# Adult Income Analysis and Classification

An end-to-end data science portfolio project using the UCI Adult Income dataset. It provides a reproducible exploratory analysis, dataset-derived visualizations, and a leakage-aware comparison of four binary classifiers.

## Project Overview

The project explores how the supplied income category (`50K or Less` or `Above 50K`) varies with education, age, occupation, and weekly working hours. A separate classification notebook predicts the income category from the available demographic and employment features.

All reported statistics and model metrics below were calculated by running the notebooks against the dataset in this repository. Descriptive associations do not demonstrate causation.

## Business Problem

Income analysis can help identify patterns across education and employment groups. This project asks:

- How is income distributed in the available dataset?
- How do observed income categories differ across age, education, occupation, and working hours?
- How do several standard classifiers perform when predicting the supplied income category?

This is an educational analysis, not a compensation decision system or a claim about current populations.

## Objectives

- Inspect and clean the available project dataset transparently.
- Quantify missing values, exact duplicate records, and income-category proportions.
- Create reproducible, readable charts from the actual data.
- Compare Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting on one stratified test split.
- Document dataset provenance, limitations, and model evaluation criteria.

## Dataset

- **Source:** [UCI Machine Learning Repository — Adult](https://archive.ics.uci.edu/dataset/2/adult)
- **Project file:** [`data/clean_income_data.csv`](data/clean_income_data.csv)
- **Input shape:** 48,842 rows × 15 columns, including the income target.
- **Target categories:** `50K or Less` and `Above 50K`.

The repository contains a preprocessed derivative, not untouched UCI source files. The original project notebook replaced `?` markers in work class, occupation, and native country with each column's mode before writing this CSV. The raw missing-value counts therefore cannot be reconstructed. See [`data/README.md`](data/README.md) for provenance and handling details. The original file was retained while being placed in the requested lowercase `data/` directory; a second byte-identical legacy copy remains under `src/`.

## Technologies

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook, and Git/GitHub. ReportLab remains a dependency for the retained legacy PDF-generation script.

## Project Structure

```text
Adult_Income_Project/
├── data/
│   ├── README.md
│   └── clean_income_data.csv
├── notebooks/
│   ├── adult_income_analysis.ipynb
│   └── adult_income_classification.ipynb
├── images/
│   ├── income_distribution.png
│   ├── education_vs_income.png
│   ├── age_distribution.png
│   ├── occupation_analysis.png
│   └── confusion_matrix.png
├── reports/
│   ├── adult_income_results.md
│   ├── model_comparison.csv
│   ├── model_feature_importance.png
│   ├── numeric_correlation.png
│   ├── roc_curves.png
│   ├── weekly_hours_by_income.png
│   └── charts/                  # Original project charts retained
├── src/                         # Original notebooks, script, and data copy retained
├── .gitignore
├── README.md
└── requirements.txt
```

## Data Cleaning Methodology

The notebooks apply the following steps to the checked-in CSV:

1. Standardize column names to lowercase snake_case.
2. Strip surrounding whitespace from text columns.
3. Convert any observable literal `?` to a missing value.
4. Normalize recognized income labels; fail explicitly if an unknown label is encountered.
5. Remove exact duplicate rows and records with no target label.
6. Preserve any remaining feature missingness in EDA; the classification pipelines impute features using training data only.

The existing CSV already has zero nulls and no `?` markers. Because selected unknown values were mode-imputed in an earlier cleaning step, the current notebooks cannot recreate that source-level missingness.

## Exploratory Data Analysis

The analysis notebook covers the dataset overview, cleaning audit, missing and duplicate analysis, income distribution, age, education, occupation, working hours, numeric correlations, key findings, and conclusion.

### Income Distribution

![Income category counts](images/income_distribution.png)

### Age Distribution

![Age distribution by income category](images/age_distribution.png)

### Education and Income

![Above-$50K share by education](images/education_vs_income.png)

### Occupation and Income

![Above-$50K share by occupation](images/occupation_analysis.png)

## Actual Project Findings

After removing 53 exact duplicate records, **48,789 rows and 15 columns** remained. No rows were removed for a missing target, and no missing values remained in the cleaned project artifact.

| Income category | Records | Percentage |
| --- | ---: | ---: |
| 50K or Less | 37,108 | 76.06% |
| Above 50K | 11,681 | 23.94% |

- Mean age was **36.88 years** for `50K or Less` and **44.28 years** for `Above 50K`.
- Mean hours worked per week were **38.84** and **45.45**, respectively; the median was 40 hours for both categories.
- `Prof-school` had the highest observed above-50K share among education categories (**73.98%**, n=834), followed by `Doctorate` (**72.56%**, n=594) and `Masters` (**54.93%**, n=2,656).
- `Exec-managerial` had the highest observed occupation-group above-50K share (**47.78%**, n=6,082).

These are unadjusted sample patterns, not causal findings. Smaller categories may have unstable rates. Additional calculated results are in [`reports/adult_income_results.md`](reports/adult_income_results.md).

## Machine Learning Methodology

The classification notebook:

- Uses the 14 non-target columns as predictors and maps `Above 50K` to the positive class.
- Removes exact duplicates before splitting to limit identical-row leakage.
- Creates one **stratified 80/20 train-test split** with `random_state=42` and uses it for all models.
- Uses a scikit-learn `Pipeline` and `ColumnTransformer`: median imputation and `StandardScaler` for numeric features; most-frequent imputation and `OneHotEncoder(handle_unknown="ignore")` for categorical features.
- Fits preprocessing only on each model's training data.
- Reports accuracy, precision, recall, F1, and ROC-AUC; creates a confusion matrix and ROC curves.
- Selects the model with the highest holdout ROC-AUC, using F1 and recall as tie-breakers.

### Model Comparison

Positive-class metrics refer to `Above 50K`. This is a single holdout result, not cross-validation.

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Gradient Boosting | 0.8702 | 0.7919 | 0.6207 | 0.6959 | **0.9238** |
| Logistic Regression | 0.8521 | 0.7312 | 0.6045 | 0.6618 | 0.9069 |
| Random Forest | 0.8551 | 0.7264 | 0.6331 | 0.6766 | 0.9053 |
| Decision Tree | 0.8199 | 0.6214 | 0.6344 | 0.6278 | 0.7563 |

Gradient Boosting ranked first by the stated ROC-AUC criterion on this test split. Its default-threshold confusion matrix is shown below; rows are actual categories and columns are predictions.

![Gradient Boosting confusion matrix](images/confusion_matrix.png)

See [`reports/model_comparison.csv`](reports/model_comparison.csv) for the full-precision values and [`reports/roc_curves.png`](reports/roc_curves.png) for the ROC comparison. The notebook also creates a feature-importance chart where the selected estimator supports it.

## Installation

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

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the Notebooks

From the project root, launch either notebook:

```bash
jupyter notebook notebooks/adult_income_analysis.ipynb
jupyter notebook notebooks/adult_income_classification.ipynb
```

Run cells from top to bottom. The notebooks locate `data/clean_income_data.csv` relative to the project root and write charts to `images/` and `reports/`. No machine-specific absolute paths are required.

## Limitations and Future Improvements

- The input is a historical, preprocessed dataset. Earlier mode imputation cannot be reversed, and results may not generalize to current populations.
- Income is thresholded rather than continuous. EDA describes associations and cannot establish causation.
- The model includes race and sex, which are sensitive attributes. Metrics alone do not measure fairness or determine whether a model is appropriate for individual decisions.
- A single holdout split is not a robust estimate of deployment performance. Further work could use cross-validation, calibration, threshold/cost analysis, subgroup fairness audits, and external validation.
- `fnlwgt` is retained as supplied; its role and treatment could be investigated in a dedicated modeling analysis.

## Author

**Sahil Vaidya**

- **GitHub:** [sahilvaidya150-png](https://github.com/sahilvaidya150-png)
- **LinkedIn:** A profile URL was not available in the repository; add the author's public LinkedIn URL before publishing.
