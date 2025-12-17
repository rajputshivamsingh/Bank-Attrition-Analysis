# Bank Customer Attrition Analysis – Project Context

## Overview

**Objective:** Identify the key factors that influence customer attrition ("Exited") in a bank and propose strategies to reduce churn.

This project performs a comprehensive Exploratory Data Analysis (EDA) on a bank customer dataset to uncover churn drivers across demographics, financial behavior, product usage, and engagement metrics.

---

## Extended Overview

### Data Collection & Scope

* **Dataset:** Bank Customer Attrition Dataset
* **Size:** ~10,000 records
* **Features:** 20+ attributes including demographics, financials, product holdings, engagement indicators
* **Target Variable:** `exited` (1 = churned, 0 = retained)

### Data Cleaning

* Standardized column names (lowercase, underscores)
* Converted blank strings to `NaN`
* Imputed missing numeric values:

  * Salary → median
  * Balance → 0
  * Satisfaction score → median
* Dropped rows with missing critical fields (gender)
* Filled missing categorical values using mode (card type)

### Feature Engineering

Created categorical bins to enable grouped analysis:

* **Salary:** Low, Medium, High, Very High, Above 2 Lakhs
* **Tenure:** 5-year intervals
* **Credit Score:** Ranges from 300–899

---

## Data Analysis

### Univariate Analysis

* Summary statistics for salary, balance, credit score, tenure
* Distribution analysis using histograms

### Bivariate Analysis

* Churn rate by gender
* Salary category vs churn
* Balance distribution by churn status
* Product ownership vs churn

### Multivariate Analysis

* Tenure group × churn × average number of products
* Credit score range × churn × product usage

---

## Data Visualization

Visualization techniques employed:

* **Histograms** – distribution analysis
* **Box plots** – financial spread by churn status
* **Bar charts** – categorical churn comparisons
* **Heatmaps** – correlation analysis among numeric features

**Libraries Used:** Matplotlib, Seaborn

---

## Trend Analysis & Insights

* Highest churn observed in customers with **≤ 3 years tenure**
* **Low satisfaction scores (≤ 3)** strongly correlate with churn
* Customers holding **only one product** show higher attrition
* Low-balance and inactive members represent high-risk segments

---

## Business Recommendations

* Strengthen onboarding and engagement during the first 2–3 years
* Improve service quality for low-satisfaction customers
* Promote cross-selling to increase product adoption
* Launch reactivation campaigns for inactive customers

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
