# Data Cleaning, Preprocessing and Feature Engineering

An end-to-end practical project using two datasets to demonstrate data-quality assessment, missing-value treatment, categorical encoding, numerical transformations, feature engineering, data splitting, leakage prevention, and reusable scikit-learn pipelines.

## Datasets
- **Titanic** — binary classification; target: `Survived`.
- **California Housing Prices** — regression; target: `median_house_value`.

For each dataset, the project includes raw, deliberately corrupted (`messy`), and cleaned CSV files.

## Project Contents
- `notebooks/` — executed Jupyter notebooks for both datasets.
- `data/` — raw, messy, and cleaned CSV files.
- `report/` — written project report.

## Reported Baseline Results
| Dataset | Model | Test result |
|---|---|---|
| Titanic | Logistic Regression | 80.6% accuracy |
| California Housing | Linear Regression | R² = 0.658; MAE ≈ $48,918 |

These are the results reported by the accompanying project report.

## Main Topics
- Missing-value analysis and imputation
- Label, ordinal, and one-hot encoding
- Scaling and log transformations
- Outlier capping using the IQR rule
- Feature engineering
- Stratified and time-based splitting
- Data leakage prevention
- scikit-learn `Pipeline` and `ColumnTransformer`

## Notes
The supplied report mentions saved `.joblib` pipeline artifacts, but those files were not included among the supplied project files.
