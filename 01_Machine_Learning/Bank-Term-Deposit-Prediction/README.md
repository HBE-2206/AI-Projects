# Bank Term Deposit Prediction

A machine learning classification project that predicts whether a bank customer will subscribe to a term deposit using demographic and campaign-related features.

## Project Structure

```text
Bank-Term-Deposit-Prediction/
├── data/
│   └── bank-full.csv
├── notebooks/
│   └── corrected_code.ipynb
├── reports/
│   └── p1.html
├── presentation/
│   └── GUI.pdf
├── README.md
└── requirements.txt
```

## Problem Statement

This is a binary classification task. The target column is `y`:
- `yes`: the customer subscribed to a term deposit.
- `no`: the customer did not subscribe.

## Workflow

1. Load and explore the Bank Marketing dataset.
2. Remove duplicate records and handle unknown values.
3. Exclude `duration` to avoid relying on information that may not be available before a campaign contact.
4. Split the data into stratified training and test sets.
5. Scale numeric features and handle outliers.
6. Train and compare classification models.

## Models

- Logistic Regression
- Random Forest
- XGBoost

Refer to the notebook's executed output cells for measured evaluation results. No unverified performance figures are claimed here.

## Run Locally

From this project directory:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\\Scripts\\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/corrected_code.ipynb
```

The notebook expects the dataset at `data/bank-full.csv` and reads it as a semicolon-separated CSV.

## Dependencies

See [requirements.txt](./requirements.txt).

## Notes

This project is intended for educational and portfolio use. Validate data handling, class imbalance treatment and evaluation methodology before applying the model to real banking decisions.
