# HR Data Analyst Internship — YuvaIntern

**Intern:** Taania Thakur  
**Program:** HR Data Analyst Virtual Internship (YuvaIntern)  
**Duration:** 4 Weeks (December 2026)  

---

## Project Overview
This repository contains all datasets, Jupyter Notebooks, statistical summaries, interactive dashboards, predictive models, and written reports completed during the 4-week **HR Data Analyst Internship**. The project follows an end-to-end HR analytics workflow—moving from raw data preparation to statistical hypothesis testing, executive data storytelling, and machine learning-based employee attrition prediction.

---

## Dataset
* **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)
* **Raw Size:** 1,470 employee records × 35 attributes
* **Cleaned Size:** 1,470 employee records × 32 informative features

---

## Repository Structure & Weekly Reports

| Week | Topic | Folder | Key Deliverables & Report |
| :---: | :--- | :--- | :--- |
| **Week 1** | Data Collection & Preparation | [`week-1-data-collection-preparation/`](./week-1-data-collection-preparation) | Raw & cleaned CSVs, Python cleaning notebook, [Week 1 Report (.docx)](./week-1-data-collection-preparation/Week1_Data_Collection_Preparation_Report.docx) |
| **Week 2** | Statistical Analysis & Trend Identification | [`week-2-statistical-analysis/`](./week-2-statistical-analysis) | Statistical & hypothesis testing notebook, Excel summary, distribution & correlation plots, [Week 2 Report (.docx)](./week-2-statistical-analysis/Week2_Report_Statistical_Analysis_&_Trend_Identification.docx) |
| **Week 3** | Data Visualization & Reporting | [`week-3-data-visualization/`](./week-3-data-visualization) | Interactive Plotly HTML dashboard, Executive HR Dashboard PNG, [Week 3 Report (.docx)](./week-3-data-visualization/Week_3_Repor_Data_Visualization_&_Reporting.docx) |
| **Week 4** | HR Metrics & Predictive Analytics | [`week-4-predictive-analytics/`](./week-4-predictive-analytics) | ML attrition prediction notebook, saved `attrition_model.pkl`, ROC & Confusion Matrix plots, [Week 4 Report (.docx)](./week-4-predictive-analytics/Week4_Predictive_Analytics_Report.docx) |

---

## Tools & Technologies
* **Programming & Environment:** Python 3, Google Colab, Jupyter Notebooks
* **Data & Statistics:** `pandas`, `numpy`, `scipy.stats`, Microsoft Excel
* **Visualization & Dashboards:** `matplotlib`, `seaborn`, `plotly`
* **Machine Learning:** `scikit-learn`, `joblib`

---

## Key HR Insights Discovered
* **Overall Attrition Rate:** **16.12%** (237 employees left out of 1,470), with the highest turnover in **Sales (20.63%)** and **Human Resources (19.05%)** compared to **Research & Development (13.84%)**.
* **Compensation Impact:** Employees who left earned significantly less on average (**$4,787.09/month**) than those who stayed (**$6,832.74/month**; Welch's t-test *p* < 0.0001), with entry-level staff under **$3,000/month** showing **28.6%** attrition.
* **Overtime Risk:** Employees working overtime had nearly **3× higher attrition** (**30.53%**) than those not working overtime (**10.44%**; Chi-Square *p* < 0.0001).
* **Role-Level Hotspots:** **Sales Representatives (39.8%)**, **Laboratory Technicians (23.9%)**, and **Human Resources (23.1%)** experienced the highest turnover.
* **Predictive Modeling (Week 4):** Balanced **Logistic Regression** outperformed Decision Tree (`max_depth=5`), achieving an **ROC-AUC of 0.7983** and **61.70% Recall** on unseen test data—identifying Laboratory Technician role, Overtime, Frequent Business Travel, and Years Since Last Promotion as top risk drivers.
