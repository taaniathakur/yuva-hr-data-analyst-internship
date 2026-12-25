# Week 1: Data Collection & Preparation

## Objective
Source a realistic Human Resources (HR) dataset and perform thorough data cleaning, standardization, and consistency validation so it is ready for statistical analysis and predictive modeling.

## Dataset
* **Source:** IBM HR Analytics Employee Attrition & Performance (Kaggle)
* **Raw Dimensions:** 1,470 rows × 35 columns (26 integer, 9 categorical text)
* **Cleaned Dimensions:** 1,470 rows × 32 columns

## Folder Contents
* `data/raw_hr_data.csv` — Original unmodified dataset.
* `data/cleaned_hr_data.csv` — Validated, cleaned dataset used across Weeks 2–4.
* `notebooks/week1_data_cleaning.ipynb` — Commented Python (`pandas`) cleaning notebook.

## Key Steps & Findings
1. **Duplicate & Missing Value Audit:** Confirmed `0` exact duplicate rows and `0` missing values across all 35 columns; included automated handling logic for pipeline reproducibility.
2. **Text Standardization:** Stripped leading/trailing whitespace across all column headers and all 9 categorical text columns (`Attrition`, `BusinessTravel`, `Department`, `EducationField`, `Gender`, `JobRole`, `MaritalStatus`, `Over18`, `OverTime`).
3. **Zero-Variance Feature Removal:** Dropped 3 constant columns (`EmployeeCount`, `Over18`, `StandardHours`) that carried no analytical variance.
4. **Domain Consistency Checks:** Verified `0` invalid working ages (`18–60` years), `0` non-positive `MonthlyIncome` values, and `0` cases where `YearsAtCompany > TotalWorkingYears`.
