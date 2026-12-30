# Customer Churn & Retention Analysis

### End-to-End Data Analytics Project | Python • SQL • Power BI

**Understanding Customer Behaviour, Identifying Churn Patterns, and Developing Data-Driven Retention Strategies**

---

## Project Overview

Customer churn is a significant challenge for subscription-based businesses. When customers discontinue their services, businesses may experience revenue loss, reduced customer lifetime value, and difficulties in maintaining long-term customer relationships.

This project focuses on analysing telecom customer data to understand customer churn behaviour, identify customer segments with higher churn rates, and discover patterns that can help businesses improve customer retention.

The project follows an end-to-end data analytics approach, combining Python for data cleaning and exploratory analysis, SQL for business-focused queries, and Power BI for dashboard development and data visualisation.

The primary objective is to transform raw customer data into meaningful business insights and actionable recommendations.

**Key Question:** Which customer segments have higher churn rates, what patterns are associated with customer churn, and how can businesses use these findings to improve retention?

---

## Project Objectives

- Analyse overall customer churn and retention performance.
- Clean and prepare the telecom customer dataset.
- Perform Exploratory Data Analysis (EDA) using Python.
- Use SQL to investigate customer behaviour and churn patterns.
- Identify customer segments with comparatively higher churn rates.
- Develop Power BI dashboards to communicate analytical findings.
- Generate meaningful business insights from the analysis.
- Recommend practical strategies to support customer retention.

---

## Dataset Information

**Dataset Name:** Telco Customer Churn  
**Dataset Source:** Kaggle – Telco Customer Churn  
**Dataset Link:** [View Dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains information about telecom customers, including demographics, account details, subscribed services, contract types, payment methods, billing information, tenure, and churn status.

### Dataset Summary

| Dataset Details | Value |
|---|---:|
| Total Customer Records | 7,043 |
| Total Features | 21 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Duplicate Customer IDs | 0 |
| Blank Values in TotalCharges | 11 |

---

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data cleaning and exploratory analysis |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| SQL | Business analysis and data querying |
| SQLite | Database management and query execution |
| Power BI | Dashboard development and data storytelling |
| Jupyter Notebook | Interactive analysis |
| GitHub | Project documentation and version control |

---

## Project Workflow

The project was completed through the following analytical stages:

### 1. Data Collection & Understanding

- Collected the Telco Customer Churn dataset from Kaggle.
- Examined the dataset structure, columns, and data types.
- Understood the customer attributes and variables relevant to churn analysis.
- Identified the key business questions to investigate.

### 2. Data Cleaning & Preparation – Python

Python and Pandas were used to prepare the dataset for analysis.

Key cleaning activities:

- Checked missing values and duplicate records.
- Identified 11 blank values in the `TotalCharges` column.
- Verified that all 11 records belonged to customers with zero tenure.
- Replaced the blank values with `0.0`.
- Converted `TotalCharges` into a numeric data type.
- Checked customer ID uniqueness.
- Verified the final cleaned dataset.

**Final Result:** 7,043 customer records with no duplicate customer IDs.

### 3. Exploratory Data Analysis – Python

Exploratory Data Analysis was performed to understand customer characteristics and identify patterns associated with churn.

The analysis covered:

- Customer churn distribution.
- Customer tenure and account characteristics.
- Monthly and total charges.
- Contract types.
- Payment methods.
- Internet service types.
- Online security and technical support.
- Customer demographics and subscribed services.

The objective was to understand the dataset before performing detailed SQL analysis and dashboard development.

### 4. SQL Business Analysis

SQL was used to perform structured business analysis and calculate important churn metrics.

Key areas analysed:

- Overall churn and retention rates.
- Churn by contract type.
- Churn across customer tenure groups.
- Churn by payment method.
- Churn by internet service.
- Churn among customers with and without additional services.
- Average monthly charges and tenure comparisons.
- Combined customer segment analysis.

These queries helped identify customer groups that deserve further attention from a business retention perspective.

### 5. Power BI Dashboard Development

Power BI was used to present the analytical findings through dashboards and visualisations.

The dashboard analysis includes:

- Overall customer and churn performance.
- Churned and retained customer distribution.
- Contract-based churn analysis.
- Customer tenure analysis.
- Payment method comparison.
- Internet service analysis.
- Additional service analysis.
- Customer segment comparisons.

The dashboards help communicate important business metrics and make customer churn patterns easier to understand.

### 6. Business Insights & Recommendations

The findings from Python, SQL, and Power BI were converted into business insights and practical recommendations.

The recommendations focus on:

- Improving early-stage customer retention.
- Reviewing month-to-month contract retention strategies.
- Investigating electronic check-related churn patterns.
- Reviewing the fiber-optic customer experience.
- Evaluating relevant additional services.
- Monitoring customer segments through retention KPIs.

---

## Key Business Metrics

The analysis covers a total of 7,043 telecom customers.

| Key Performance Indicator | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Overall Churn Rate | 26.54% |
| Overall Retention Rate | 73.46% |
| Average Customer Tenure | 32.37 Months |
| Average Monthly Charges | 64.76 |

---

## Key Business Insights

The analysis identified several important patterns across different customer segments.

### 1. Contract Type Analysis

| Contract Type | Churn Rate |
|---|---:|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

**Insight:** Month-to-month customers have a considerably higher churn rate than customers with one-year and two-year contracts.

This highlights contract type as an important area to investigate when developing customer retention strategies.

### 2. Customer Tenure Analysis

| Tenure Group | Churn Rate |
|---|---:|
| 0–12 Months | 47.44% |
| 13–24 Months | 28.71% |
| 25–48 Months | 20.39% |
| 49–72 Months | 9.51% |

**Insight:** Customers in their first 12 months have the highest churn rate. Churn rates generally decrease across the longer-tenure groups.

This indicates the importance of customer onboarding and early engagement.

### 3. Payment Method Analysis

| Payment Method | Churn Rate |
|---|---:|
| Electronic Check | 45.29% |
| Mailed Check | 19.11% |
| Bank Transfer (Automatic) | 16.71% |
| Credit Card (Automatic) | 15.24% |

**Insight:** Electronic check users have the highest churn rate among the payment method categories analysed.

Businesses should investigate whether payment experience, convenience, or other customer characteristics are associated with this pattern.

### 4. Internet Service Analysis

| Internet Service | Churn Rate |
|---|---:|
| Fiber Optic | 41.89% |
| DSL | 18.96% |
| No Internet Service | 7.40% |

**Insight:** Fiber-optic customers show a higher churn rate compared with DSL and customers without internet service.

This segment deserves further investigation into pricing, service quality, and customer experience.

### 5. Additional Services Analysis

| Service Category | Churn Rate |
|---|---:|
| No Online Security | 41.77% |
| Online Security | 14.61% |
| No Tech Support | 41.64% |
| Tech Support | 15.17% |

**Insight:** Customers without online security and technical support show higher churn rates than customers with these services.

These findings indicate an association between additional services and customer retention. They do not establish that the services themselves cause lower churn.

### 6. Customer Charges & Tenure Comparison

| Metric | Churned Customers | Retained Customers |
|---|---:|---:|
| Average Monthly Charges | 74.44 | 61.27 |
| Average Tenure | 17.98 Months | 37.57 Months |

**Insight:** Churned customers have higher average monthly charges and lower average tenure than retained customers.

This suggests that pricing and the early customer experience are useful areas for further investigation.

### 7. Combined Customer Segment Analysis

**Month-to-month customers using fiber-optic internet have a churn rate of 54.61%.**

This combined customer segment represents an important area for further investigation and targeted retention analysis.

---

## Business Recommendations

Based on the findings, the following recommendations are proposed:

| Priority Area | Recommended Action |
|---|---|
| Early Customer Retention | Improve onboarding and proactively engage customers during their first 12 months. |
| Contract Retention | Review contract benefits and suitable long-term subscription incentives. |
| Payment Experience | Investigate electronic check-related churn patterns and evaluate convenient payment alternatives. |
| Fiber-Optic Customers | Review service quality, pricing, complaints, and customer support experience. |
| Additional Services | Evaluate relevant online security and technical support offerings. |
| Customer Monitoring | Track churn across tenure, contract, payment, and service categories. |
| Performance Measurement | Monitor retention KPIs and evaluate initiatives through controlled experiments. |

These recommendations are proposed business actions based on observed patterns. Their effectiveness would need to be tested using real-world customer data.

---

## Power BI Dashboard

The Power BI dashboard was developed to present customer churn performance and segment-level analysis in a visual format.

The dashboard documentation explains the purpose of the dashboard pages, KPIs, visuals, and analytical interpretation.

**Dashboard Files:**

- [View Dashboard PDF](04_PowerBI_Dashboard/Churn_Analysis_Dashboards.pdf)
- [Power BI Template (.pbit)](04_PowerBI_Dashboard/Churn_Analysis_Dashboards.pbit)

The `.pbit` file is a Power BI template. A standalone `.pbix` file is not included in this repository.

---

## Repository Structure

```text
Customer-Churn-Retention-Analysis/
│
├── 01_Dataset/
│   └── Customer_Churn_Cleaned.csv
│
├── 02_Python_EDA/
│   └── Customer_Churn_EDA.ipynb
│
├── 03_SQL_Analysis/
│   ├── Customer_Churn_Analysis_Queries.sql
│   ├── Customer_Churn_SQL_Analysis_Final.ipynb
│   └── SQL_Analysis_Results.md
│
├── 04_PowerBI_Dashboard/
│   ├── Churn_Analysis_Dashboards.pdf
│   └── Churn_Analysis_Dashboards.pbit
│
├── 05_Project_Documentation/
│   ├── 01_Project_Overview.pdf
│   ├── 01_Project_Overview.md
│   ├── 02_Business_Insights.pdf
│   ├── 02_Business_Insights.md
│   ├── 03_Business_Recommendations.pdf
│   ├── 03_Business_Recommendations.md
│   ├── 04_Dashboard_Explanation.pdf
│   └── 04_Dashboard_Explanation.md
│
└── README.md
```

---

## Project Documentation

Detailed project documentation is available in the `05_Project_Documentation` folder.

The documents provide additional information beyond this README.

### PDF Reports

1. [01 – Project Overview](05_Project_Documentation/01_Project_Overview.pdf)
2. [02 – Business Insights](05_Project_Documentation/02_Business_Insights.pdf)
3. [03 – Business Recommendations](05_Project_Documentation/03_Business_Recommendations.pdf)
4. [04 – Dashboard Explanation](05_Project_Documentation/04_Dashboard_Explanation.pdf)

### Markdown Documentation

1. [01 – Project Overview](05_Project_Documentation/01_Project_Overview.md)
2. [02 – Business Insights](05_Project_Documentation/02_Business_Insights.md)
3. [03 – Business Recommendations](05_Project_Documentation/03_Business_Recommendations.md)
4. [04 – Dashboard Explanation](05_Project_Documentation/04_Dashboard_Explanation.md)

---

## Important Notes & Limitations

- This project uses historical telecom customer data.
- The analysis identifies associations and patterns; it does not establish causal relationships.
- Customer segments with higher churn rates are identified for further investigation. They are not outputs of a validated predictive risk model.
- This project does not include a machine learning churn prediction model.
- The Power BI deliverables include a `.pbit` template and dashboard PDF. A standalone `.pbix` file is not included.
- Charge values are presented in the dataset's numeric units. No currency symbol is assumed.
- Business recommendations are proposed strategies and have not been validated through real-world retention experiments.

---

## Final Project Outcome

This project demonstrates an end-to-end data analytics workflow, covering:

- Data collection and understanding.
- Data cleaning and preparation using Python.
- Exploratory Data Analysis.
- SQL-based business analysis.
- Power BI dashboard development.
- Customer churn and retention analysis.
- Business insight generation.
- Data-driven business recommendations.
- Professional project documentation.

Through this project, I strengthened my practical understanding of data preparation, analytical thinking, SQL querying, dashboard development, and communicating business findings.

---

## About Me

**Ajay Sharma**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/ajaysharma-dataanalyst/)
- **GitHub:** [databyajay](https://github.com/databyajay)

---

**Thank you for visiting this project!**

Feel free to explore the notebooks, SQL queries, Power BI deliverables, and project documentation to understand the complete analytical workflow.
