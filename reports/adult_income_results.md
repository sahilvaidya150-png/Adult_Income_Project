# Adult Income Project Results

These values were calculated by executing the project notebooks against `data/clean_income_data.csv`. The checked-in CSV is a previously cleaned derivative; it is not the untouched UCI source.

## Input and cleaning

| Measure | Observed value |
| --- | ---: |
| Input rows | 48,842 |
| Input columns | 15 |
| Null or `?` markers observed after normalization, before row removal | 0 |
| Exact duplicate rows removed | 53 |
| Rows without an income label removed | 0 |
| Rows after cleaning | 48,789 |
| Missing values after cleaning | 0 |

The original project notebook mode-imputed `?` values in work class, occupation, and native country before producing the available CSV. Consequently, the original raw-source missing-value counts cannot be reconstructed. See [data/README.md](../data/README.md) for details.

## Exploratory findings

| Income category | Records | Share | Mean age | Mean hours/week |
| --- | ---: | ---: | ---: | ---: |
| 50K or Less | 37,108 | 76.06% | 36.88 | 38.84 |
| Above 50K | 11,681 | 23.94% | 44.28 | 45.45 |

Both groups have a median of 40 weekly hours. The `Prof-school` education category has the largest observed above-50K share (73.98%, n=834), followed by `Doctorate` (72.56%, n=594) and `Masters` (54.93%, n=2,656). `Exec-managerial` has the largest occupation-group above-50K share (47.78%, n=6,082). These are unadjusted associations; category rates are not causal estimates.

## Classification benchmark

All models used the same stratified 80/20 holdout split (`random_state=42`), with preprocessing fitted within each training pipeline. The selected model maximized holdout ROC-AUC; F1 and recall were tie-breakers. Values are rounded to four decimals.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Gradient Boosting | 0.8702 | 0.7919 | 0.6207 | 0.6959 | 0.9238 |
| Logistic Regression | 0.8521 | 0.7312 | 0.6045 | 0.6618 | 0.9069 |
| Random Forest | 0.8551 | 0.7264 | 0.6331 | 0.6766 | 0.9053 |
| Decision Tree | 0.8199 | 0.6214 | 0.6344 | 0.6278 | 0.7563 |

Gradient Boosting ranked first by ROC-AUC on this split. At the default 0.5 threshold, its confusion matrix on the test data is:

| Actual \ Predicted | 50K or Less | Above 50K |
| --- | ---: | ---: |
| 50K or Less | 7,041 | 381 |
| Above 50K | 886 | 1,450 |

This is a single holdout evaluation, not cross-validation or a fairness assessment. It should not be interpreted as evidence that the classifier is suitable for decisions about individuals. Full results are in [model_comparison.csv](./model_comparison.csv), and the executed code is in [adult_income_classification.ipynb](../notebooks/adult_income_classification.ipynb).
