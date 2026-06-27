# Hospital Readmission Prediction

Machine learning project for predicting the risk of 30-day hospital readmission in diabetic patients using explainable artificial intelligence (SHAP).

---

## Overview

Hospital readmission within 30 days is an important indicator of healthcare quality. This project aims to predict whether a diabetic patient will be readmitted within 30 days after discharge using machine learning.

The project includes:

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Model Training
- Hyperparameter Optimization
- Model Evaluation
- Explainable AI (SHAP)

---

## Project Highlights

- End-to-end machine learning pipeline
- Data preprocessing and feature engineering
- Model comparison and evaluation
- Hyperparameter optimization using GridSearchCV
- Explainable AI with SHAP
- Clinical dataset analysis

---

## Machine Learning Pipeline

```text
Raw Data
    │
    ▼
Data Cleaning
    │
    ▼
Feature Engineering
    │
    ▼
Model Training
    │
    ▼
Hyperparameter Tuning
    │
    ▼
Evaluation
    │
    ▼
SHAP Explainability
```

---

## Models

Three supervised machine learning models were trained and compared:

| Model | Purpose |
|--------|---------|
| Logistic Regression | Baseline linear model |
| Decision Tree | Interpretable non-linear model |
| Random Forest | Ensemble model with feature importance and SHAP analysis |

Hyperparameter optimization was performed using **GridSearchCV**.

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-blue?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Dataset

This project uses the **Diabetes 130-US Hospitals for Years 1999–2008** dataset from the **UCI Machine Learning Repository**.

The dataset contains over 100,000 hospital admissions and is widely used for research on predicting hospital readmissions.

---

## Repository Structure

```text
Hospital-Readmission-Prediction/

├── notebooks/
│   └── readmission-ml.ipynb

├── images/

├── requirements.txt

├── README.md

├── LICENSE

└── .gitignore
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/DaryaTaschi/Hospital-Readmission-Prediction.git
```

Navigate to the project directory

```bash
cd Hospital-Readmission-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook and open

```bash
jupyter notebook notebooks/readmission-ml.ipynb
```

---

## Results

The project compares several machine learning models for predicting hospital readmission and demonstrates their performance together with model interpretability using SHAP.

### Confusion Matrix

<p align="center">
  <img src="images/confusion_matrix.png" width="500">
</p>

### SHAP Summary Plot

<p align="center">
  <img src="images/shap_summary.png" width="700">
</p>

### Feature Importance

<p align="center">
  <img src="images/feature_importance.png" width="700">
</p>

SHAP explainability provides insight into the contribution of individual features, improving model transparency and supporting interpretation of the predictions.

---

## Future Improvements

- XGBoost
- CatBoost
- LightGBM
- Optuna