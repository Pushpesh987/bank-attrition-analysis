# 🏦 Bank Customer Attrition Analysis — Churn Prediction & Retention Insights

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

## 📌 Project Overview

> Performed comprehensive exploratory data analysis on a **bank customer dataset** across Indian states — investigating **customer churn drivers** through demographic profiling, financial behavior analysis, product usage patterns, feedback/satisfaction scoring, and state-level segmentation to provide actionable retention strategies.

The analysis covers **5 major sections**: Data Preprocessing (missing values, outliers, encoding), Demographic Analysis (age, gender, state, income, employment), Product & Service Analysis (credit cards, loans, FDs, tenure, credit score), Feedback Analysis (satisfaction scores, complaints, loyalty points), and Financial Analysis (salary, balance, product-balance relationship).

---

## ❓ Business Questions Answered

- What is the overall churn rate, and which customer segments are most at risk?
- How do demographics (age, gender, state, income) correlate with churn?
- Which states and regions have the highest attrition rates?
- Do product holdings (credit cards, loans, FDs) affect retention?
- Is there a relationship between satisfaction scores and churn?
- Do complainers churn at a higher rate than non-complainers?
- Are high-salary, high-balance customers more likely to stay?
- How does the number of products affect balance and churn behavior?

---

## 📊 Key Findings

| Insight | Detail |
|---|---|
| 📉 Overall Churn Rate | 19.6% — roughly 1 in 5 customers leave the bank |
| 🏙️ Top Churn State | Maharashtra leads at 34.1% of all churned customers |
| 👥 Churn by Age | Peak churn in the 45–65 age range; very low churn below 30 and above 80 |
| 🧑‍🤝‍🧑 Gender Pattern | Balanced male-female churn; no significant gender-based disparity |
| 💰 Salary Impact | Churn occurs across all salary bands — not a strong standalone predictor |
| 📊 Product Usage | Customers with 1–2 products have highest retention; 3+ products show higher churn risk |
| 💳 Credit Card | Credit card holders and non-holders show similar churn rates |
| 📋 Complaints | Among complainers, 37.7% churned — nearly 2× the overall rate of 19.6% |
| ⭐ Satisfaction | Satisfaction scores are uniformly distributed across churned/retained — weak predictor |
| 💵 Balance Pattern | Churned customers tend to have lower balances across product counts |
| 🏦 FD Holders | FD holders show a churn rate similar to overall — FDs don't guarantee retention |
| 📈 Tenure | Shorter tenure groups show slightly higher churn; loyalty builds over time |
| 🏢 Employment | Churn patterns vary across employment types — self-employed and part-time show different behaviors |

---

## 🔬 Analysis Sections

### 1. Data Loading & Preprocessing
> Loaded dataset, standardized column names, handled missing values (median imputation for salary/balance, mode for credit score), detected and capped outliers using IQR method, encoded categorical variables.

**Visuals:** Salary & balance boxplots (before/after outlier treatment), categorical distribution plots

### 2. Demographic Analysis
> Analyzed churn across age, gender, state, income brackets, region, and employment type.

**Key Visuals:**
- Customer Churn Proportion (80.4% retained, 19.6% churned)
- Churn Proportion by State (Maharashtra 34.1%, Karnataka 20.7%, Tamil Nadu 20.1%)
- Age vs Number of Customers (churned vs non-churned)
- Churn by Gender, Income Category, Region, Employment Type

### 3. Product & Service Analysis
> Investigated how credit cards, loans, FDs, tenure, credit scores, and number of products relate to churn.

**Key Visuals:**
- Product Distribution by Churn Status
- Tenure Group vs Avg Products by Churn
- Credit Score Range vs Avg Products by Churn
- Loan & FD ownership churn comparison

### 4. Feedback Analysis
> Tested three assumptions: (1) low satisfaction + low loyalty → churn, (2) lower satisfaction scores → churn, (3) complainers churn more.

**Key Visuals:**
- Satisfaction Score vs Points Earned scatter (by churn)
- Satisfaction Score Distribution histogram
- Churn Distribution Among Complainers pie chart (62.3% stayed, 37.7% left)

### 5. Financial Analysis
> Explored salary-balance relationships, product count vs. balance, and FD holders' churn behavior.

**Key Visuals:**
- Salary vs Balance scatter by Churn Status
- Average Balance by Number of Products and Churn
- Churn Distribution Among FD Holders

---

## 🛠 Technical Implementation

- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Data Source:** Indian bank customer dataset (~10,000+ records, 20+ columns)
- **Cleaning:** Median/mode imputation, IQR-based outlier capping (salary, balance), column standardization
- **Feature Engineering:** Salary categories (Low/Medium/High/Very High), income bins, tenure groups, credit score ranges, price categories
- **Visualization:** 36 plots including pie charts, bar plots, scatter plots, boxplots, histograms, grouped/stacked bars

---

## 📸 Analysis Screenshots

### Churn Overview
#### Customer Churn Proportion
![Churn Proportion](screenshots/plot_12_cell44.png)

#### Churn Proportion by State
![Churn by State](screenshots/plot_13_cell46.png)

---

### Demographic Analysis
#### Age vs Number of Customers (Churned vs Non-Churned)
![Age vs Churn](screenshots/plot_14_cell48.png)

#### Age Distribution by Churn Status
![Age Distribution](screenshots/plot_15_cell50.png)

#### Churn by Gender and State
![Gender State Churn](screenshots/plot_17_cell54.png)

#### Churn by Income Category
![Income Churn](screenshots/plot_18_cell56.png)

#### Churn by Employment Type
![Employment Churn](screenshots/plot_21_cell63.png)

---

### Product & Service Analysis
#### Product Distribution by Churn
![Product Distribution](screenshots/plot_27_cell78.png)

#### Tenure Group vs Avg Products by Churn
![Tenure Products](screenshots/plot_28_cell80.png)

#### Credit Score vs Avg Products by Churn
![Credit Score Products](screenshots/plot_29_cell82.png)

---

### Feedback Analysis
#### Satisfaction vs Points Earned by Churn
![Satisfaction vs Points](screenshots/plot_30_cell88.png)

#### Satisfaction Score Distribution
![Satisfaction Distribution](screenshots/plot_31_cell90.png)

#### Churn Distribution Among Complainers
![Complainers Churn](screenshots/plot_32_cell92.png)

---

### Financial Analysis
#### Salary vs Balance by Churn Status
![Salary vs Balance](screenshots/plot_33_cell97.png)

#### Average Balance by Products and Churn
![Balance by Products](screenshots/plot_34_cell99.png)

#### Churn Among FD Holders
![FD Holders Churn](screenshots/plot_35_cell101.png)

---

## 💡 Recommendations

Based on the analysis, the following actions are recommended:

1. **Focus retention on Maharashtra & Karnataka** — together they account for 55% of all churned customers; state-specific loyalty programs are critical
2. **Target the 45–65 age group** — this segment shows peak churn; personalized engagement and dedicated relationship managers could improve retention
3. **Act on complaints immediately** — complainers churn at 37.7% (2× overall rate); a rapid complaint resolution process is essential
4. **Monitor multi-product customers** — customers with 3+ products paradoxically churn more; investigate product satisfaction and simplify offerings
5. **Don't rely on satisfaction scores alone** — satisfaction is uniformly distributed across churned/retained; deeper engagement metrics are needed
6. **Build tenure-based loyalty rewards** — shorter tenure shows higher churn; early engagement programs in the first 2 years are crucial
7. **Investigate low-balance churners** — churned customers tend to have lower balances; proactive outreach when balances drop could prevent exits

---
