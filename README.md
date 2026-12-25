# HR Data Analyst Internship — YuvaIntern

**Intern:** Taania Thakur  
**Program:** HR Data Analyst Virtual Internship (YuvaIntern)  
**Duration:** 4 Weeks (December 2026)  

---

## Project Overview
This repository contains all datasets, Jupyter Notebooks, statistical summaries, interactive dashboards, and predictive models completed during the 4-week **HR Data Analyst Internship**. The project follows an end-to-end HR analytics workflow—moving from raw data preparation to statistical hypothesis testing, executive data storytelling, and machine learning-based employee attrition prediction.

---

## Dataset
* **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)
* **Raw Size:** 1,470 employee records × 35 attributes
* **Cleaned Size:** 1,470 employee records × 32 informative features

---

## Repository Structure

| Week | Topic | Folder | Key Deliverables |
| :---: | :--- | :--- | :--- |
| **Week 1** | Data Collection & Preparation | [`week-1-data-collection-preparation/`](./week-1-data-collection-preparation) | Raw & cleaned CSVs, Python data-cleaning & validation notebook |
| **Week 2** | Statistical Analysis & Trend Identification | [`week-2-statistical-analysis/`](./week-2-statistical-analysis) | Descriptive & inferential stats notebook, Excel summary (`week2_statistical_summary.xlsx`), distribution & correlation plots |
| **Week 3** | Data Visualization & Reporting | [`week-3-data-visualization/`](./week-3-data-visualization) | Interactive Plotly HTML dashboard, annotated Executive HR Dashboard PNG |
| **Week 4** | HR Metrics & Predictive Analytics | [`week-4-predictive-analytics/`](./week-4-predictive-analytics) | Machine learning attrition prediction notebook (Logistic Regression & Decision Tree), ROC-AUC & Confusion Matrix evaluations |

---

## Tools & Technologies
* **Programming & Environment:** Python 3, Google Colab, Jupyter Notebooks
* **Data & Statistics:** `pandas`, `numpy`, `scipy.stats`, Microsoft Excel
* **Visualization & Dashboards:** `matplotlib`, `seaborn`, `plotly`
* **Machine Learning:** `scikit-learn`

---

## Key HR Insights Discovered
* **Overall Attrition Rate:** **16.12%** (237 employees left out of 1,470), with the highest turnover in **Sales (20.63%)** and **Human Resources (19.05%)** compared to **Research & Development (13.84%)**.
* **Compensation Impact:** Employees who left earned significantly less on average (**$4,787.09/month**) than those who stayed (**$6,832.74/month**; Welch's t-test *p* < 0.0001).
* **Overtime Risk:** Employees working overtime had nearly **3× higher attrition** (**30.53%**) than those not working overtime (**10.44%**; Chi-Square *p* < 0.0001).
