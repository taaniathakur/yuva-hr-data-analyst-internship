# Week 4: HR Metrics & Predictive Analytics

## Objective
Build, evaluate, and interpret machine learning classification models to predict employee attrition (`Attrition = Yes/No`) using the cleaned HR dataset.

## Tools Used
* **Python:** `pandas`, `scikit-learn` (preprocessing, train/test split, Logistic Regression, Decision Tree), `matplotlib`, `seaborn`

## Folder Contents
* `notebooks/week4_predictive_analytics.ipynb` — Feature engineering, model training, tuning, and evaluation notebook.
* `outputs/` — Confusion matrices, ROC curves, and feature importance charts.

## Modeling Workflow
1. **Target & Feature Preparation:** Encode categorical features (one-hot encoding / binary mapping) and separate predictors from the target (`Attrition`).
2. **Train/Test Split:** Stratified split to preserve the `16.12%` attrition class ratio in both training and testing sets.
3. **Model Training & Comparison:** Train and compare **Logistic Regression** and **Decision Tree** classifiers.
4. **Evaluation:** Assess model performance using **Accuracy, Precision, Recall, F1-Score, Confusion Matrix, and ROC-AUC Curve**, and extract top attrition predictors for HR action.
