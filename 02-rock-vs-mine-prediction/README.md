# Rock vs Mine Prediction

A supervised machine-learning project that classifies sonar signals as either a **Rock (R)** or a **Mine (M)** using Logistic Regression.

## Project Overview

The notebook loads the sonar dataset, explores its structure and class distribution, separates features from labels, performs a stratified train/test split, trains a Logistic Regression classifier, evaluates accuracy on both splits, and demonstrates prediction for a single input sample.

## Dataset

- File: `sonar.csv`
- Shape: 208 rows × 61 columns
- Features: 60 numeric sonar measurements
- Target: final column (column index 60)
- Labels: `R` = Rock, `M` = Mine
- Class counts: 97 Rock samples and 111 Mine samples

## Model and Workflow

- Python
- NumPy
- pandas
- scikit-learn
- `train_test_split` with `test_size=0.1`, `stratify=Y`, and `random_state=1`
- Logistic Regression
- Accuracy score on training and test sets

## Run

1. Install dependencies:

   ```bash
   pip install numpy pandas scikit-learn jupyter
   ```

2. Place `sonar.csv` in a folder named `data/` beside the notebook.
3. Open and run `Project_1_Rock_vs_Mine_Prediction.ipynb`.

## Results

The supplied notebook calculates training and test accuracy when executed. No numerical accuracy result is embedded in the notebook's saved outputs, so results are intentionally not reported here.

## Files

- `Project_1_Rock_vs_Mine_Prediction.ipynb` — notebook.
- `data/sonar.csv` — dataset.

## Notes

This is a baseline classification exercise. The notebook uses the original workflow and parameters as supplied; no additional tuning or model comparison is claimed.
