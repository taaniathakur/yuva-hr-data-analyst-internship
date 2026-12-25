# Week 2: Statistical Analysis & Trend Identification

## Objective
Apply descriptive and inferential statistical techniques to `cleaned_hr_data.csv` to uncover workforce distributions, compensation patterns, and statistically significant drivers of employee attrition.

## Tools Used
* **Python:** `pandas`, `numpy`, `scipy.stats`, `matplotlib`, `seaborn`

## Folder Contents
* `notebooks/week2_statistical_analysis.ipynb` — Statistical analysis and hypothesis testing notebook.
* `outputs/week2_statistical_summary.xlsx` — Exported Excel workbook with Descriptive Statistics, Department Attrition %, and Correlation Matrix sheets.
* `outputs/histograms_hr_distributions.png` — Distributions of `Age`, `MonthlyIncome`, and `YearsAtCompany`.
* `outputs/boxplots_attrition.png` — `MonthlyIncome` and `Age` comparisons by `Attrition`.
* `outputs/scatter_experience_income.png` — `TotalWorkingYears` vs. `MonthlyIncome` colored by `Attrition`.
* `outputs/correlation_heatmap.png` — Pearson correlation matrix of core numeric HR metrics.

## Key Findings
* **Attrition Baseline:** Overall attrition is **16.12%** (237 leavers vs. 1,233 retained), highest in **Sales (20.63%)** and **Human Resources (19.05%)** compared to **Research & Development (13.84%)**.
* **Distribution & Skewness:** `MonthlyIncome` is strongly right-skewed (`1.37`; mean `$6,502.93` vs. median `$4,919.00`), as is `YearsAtCompany` (`1.76`; mean `7.01` vs. median `5.0`).
* **Independent Welch's T-Test (`MonthlyIncome` vs. `Attrition`):** Employees who left earned significantly less (`$4,787.09` vs. `$6,832.74`; `t = -7.4826`, `p < 0.0001`).
* **Chi-Square Test (`OverTime` vs. `Attrition`):** Working overtime is strongly associated with attrition (`30.53%` attrition for overtime staff vs. `10.44%` for non-overtime staff; `χ² = 87.5643`, `p < 0.0001`).
