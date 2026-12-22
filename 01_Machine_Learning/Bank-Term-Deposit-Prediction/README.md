# Bank Term Deposit Prediction

An end-to-end machine learning project that predicts whether a bank customer will subscribe to a term deposit using demographic and campaign-related data.

## Project contents

- `corrected_code.ipynb` — notebook containing data exploration, preprocessing, model training, and evaluation.
- `bank-full.csv` — Bank Marketing dataset used by the notebook (semicolon-delimited).
- `p1.html` — HTML project report / pipeline walkthrough.
- `GUI.pdf` — project presentation.

## Problem statement

This is a binary classification task. The target column is `y`:
- `yes`: the customer subscribed to a term deposit.
- `no`: the customer did not subscribe.

The dataset is imbalanced, so the workflow considers class imbalance during model training.

## Workflow

1. Load and explore the dataset.
2. Remove duplicate records and handle `unknown` values.
3. Remove `duration` to avoid using information that may not be available before a campaign contact.
4. Separate features and target, then create stratified train/test sets.
5. Handle numeric outliers using training-set quantiles.
6. Scale features.
7. Train and compare classification models.

## Models

- Logistic Regression
- Random Forest
- XGBoost

The notebook contains the implementation and evaluation code. Refer to its output cells for the measured results; no performance figures are asserted here.

## Run locally

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook corrected_code.ipynb
```

Keep `bank-full.csv` in the same directory as the notebook.

## Notes

- The CSV is read with `sep=';'`.
- Install XGBoost separately through the requirements file.
- This repository is for educational and portfolio purposes; validate the pipeline and metrics before using it in a real banking workflow.
