# AI & Machine Learning Projects

A hands-on portfolio of **19 Machine Learning projects**, plus additional data-preprocessing and feature-engineering work. This repository documents practical experiments in supervised learning, unsupervised learning, natural language processing, recommendation systems, and applied data analysis.

> **Focus:** Machine Learning foundations and applied AI. Computer Vision projects are highlighted separately in the author's profile and dedicated repositories.

## Project Index

All 19 projects below are stored under `projects/`. Open a project folder for its notebook, project-specific README, and dataset files where included.

| # | Project | Area | Notebook / Folder |
|---:|---|---|---|
| 01 | [Rock vs. Mine Prediction](projects/01-rock-vs-mine/) | Binary classification / signal data | Logistic Regression |
| 02 | [Diabetes Prediction](projects/02-diabetes-prediction/) | Healthcare classification | Classification |
| 03 | [House Price Prediction](projects/03-house-price-prediction/) | Regression | Price estimation |
| 04 | [Fake News Prediction](projects/04-fake-news-prediction/) | NLP / text classification | News classification |
| 05 | [Loan Status Prediction](projects/05-loan-status-prediction/) | Financial classification | Loan approval |
| 06 | [Wine Quality Prediction](projects/06-wine-quality-prediction/) | Classification / quality analysis | Quality prediction |
| 07 | [Car Price Prediction](projects/07-car-price-prediction/) | Regression | Price estimation |
| 08 | [Gold Price Prediction](projects/08-gold-price-prediction/) | Regression / financial data | Price prediction |
| 09 | [Credit Card Fraud Detection](projects/09-credit-card-fraud-detection/) | Classification / imbalanced data | Fraud detection |
| 10 | [Heart Disease Prediction](projects/10-heart-disease-prediction/) | Healthcare classification | Risk classification |
| 11 | [Medical Insurance Cost Prediction](projects/11-medical-insurance-cost/) | Regression | Cost estimation |
| 12 | [BigMart Sales Prediction](projects/12-bigmart-sales/) | Regression / retail analytics | Sales prediction |
| 13 | [Customer Segmentation](projects/13-customer-segmentation/) | Unsupervised learning | K-Means clustering |
| 14 | [Parkinson's Disease Detection](projects/14-parkinsons-detection/) | Healthcare classification | Disease classification |
| 15 | [Titanic Survival Prediction](projects/15-titanic-survival/) | Binary classification | Survival prediction |
| 16 | [Calories Burnt Prediction](projects/16-calories-burnt/) | Regression | Calories estimation |
| 17 | [Spam Mail Prediction](projects/17-spam-mail/) | NLP / text classification | Spam detection |
| 18 | [Movie Recommendation System](projects/18-movie-recommendation/) | Recommendation systems | Recommendations |
| 19 | [Breast Cancer Classification](projects/19-breast-cancer-classification/) | Healthcare classification | Logistic Regression |

## Additional Projects

These earlier projects remain at the repository root and are intentionally kept separate from the numbered collection:

- [Data Cleaning, Preprocessing & Feature Engineering](01-data-cleaning-preprocessing-feature-engineering/) — practical workflows using Titanic and California Housing datasets, including pipelines and leakage prevention.
- [Rock vs. Mine Prediction — standalone version](02-rock-vs-mine-prediction/) — an additional copy of the sonar classification exercise.

## Repository Structure

```text
AI-Projects/
├── README.md
├── 01-data-cleaning-preprocessing-feature-engineering/
├── 02-rock-vs-mine-prediction/
└── projects/
    ├── 01-rock-vs-mine/
    ├── 02-diabetes-prediction/
    ├── 03-house-price-prediction/
    ├── ...
    └── 19-breast-cancer-classification/
```

Each numbered project has:
- A Jupyter Notebook containing the workflow.
- A project-level `README.md` with an overview and run notes.
- A `data/` directory when data files are included or expected.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/HBE-2206/AI-Projects.git
cd AI-Projects
```

### 2. Set up Python

Create a virtual environment (recommended):

**Windows PowerShell**
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the dependencies

The root `requirements.txt` installs the common environment for the introductory notebooks. Some projects require additional packages; install those as documented in the selected project README or notebook.

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Open a notebook

For example:

```bash
jupyter notebook projects/01-rock-vs-mine/Project_1_Rock_vs_Mine_Prediction.ipynb
```

Run notebook cells in order. Some projects may require downloading a dataset or installing additional libraries; check that project's README first.

## Main Learning Areas

- Data cleaning, exploratory data analysis, and feature engineering
- Classification and regression workflows
- Model evaluation and train/test validation
- Imbalanced classification
- Clustering and customer segmentation
- Natural language processing fundamentals
- Recommendation systems
- Reproducible notebooks and project documentation

## Data, Results & Responsible Use

- Dataset sources, availability, and licenses vary. Review each dataset's original terms before reuse.
- Some datasets are bundled; others may need to be downloaded separately. The project README explains known requirements.
- Reported metrics belong to the saved notebook outputs or project documentation. Re-run the notebook to reproduce them in your environment.
- Healthcare-related notebooks are educational demonstrations only and must not be used for medical diagnosis or treatment decisions.
- Financial predictions are educational exercises, not investment recommendations.

## Author

**Hazem Elshafey**  
AI & Computer Vision | Robotics & Embedded AI

- GitHub: [@HBE-2206](https://github.com/HBE-2206)
- LinkedIn: [Hazem Elshafey](https://www.linkedin.com/in/hazem-el-shafey-b56405331)
- Email: [hm2502630@gmail.com](mailto:hm2502630@gmail.com)

---

If you find this collection useful, consider starring the repository.
