Customer Churn & Retention Analysis

An End-to-End Data Analytics Project Using Python, SQL & Power BI

Turning Customer Data into Business Insights to Understand Churn and Improve Retention

Project Overview

Customer churn is one of the major challenges faced by subscription-based businesses. Losing existing customers can affect revenue, customer relationships, and long-term business growth.

This project focuses on analysing telecom customer data to understand customer churn behaviour, identify customer segments with comparatively higher churn rates, and develop actionable business recommendations to improve customer retention.

Using Python, SQL, and Power BI, the project follows an end-to-end data analytics workflow — from data cleaning and exploratory analysis to business insights, dashboard development, and recommendations.

The goal is not just to identify how many customers leave, but also to understand which customer segments experience higher churn and where businesses should focus their retention efforts.

Project Objectives

Understand overall customer churn and retention performance.

Clean and prepare the raw telecom customer dataset.

Perform Exploratory Data Analysis (EDA) using Python.

Analyse customer behaviour and churn patterns using SQL.

Identify customer segments with higher churn rates.

Develop interactive Power BI dashboards.

Translate analytical findings into practical business recommendations.

Present the complete analysis through structured project documentation.

Dataset Overview

Dataset: Telco Customer Churn
Source: Kaggle – IBM Telco Customer Churn Dataset
Dataset Link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Dataset Information

Details

Total Customer Records

7,043

Total Features

21

Churned Customers

1,869

Retained Customers

5,174

Duplicate Customer IDs

0

Blank TotalCharges Values

11

The dataset contains customer demographics, account information, subscribed services, contract details, payment methods, billing information, tenure, and churn status.

Tools & Technologies

Tool

Purpose

Python

Data cleaning, EDA and analysis

Pandas

Data manipulation and preparation

NumPy

Numerical operations

Matplotlib & Seaborn

Exploratory data visualisation

SQL

Data querying and business analysis

SQLite

Database management and SQL execution

Power BI

Interactive dashboards and data storytelling

Jupyter Notebook

Analysis documentation

GitHub

Project version control and portfolio presentation

Project Workflow

1. Data Collection & Understanding

Obtained the Telco Customer Churn dataset from Kaggle.

Examined the dataset structure, columns, data types, and customer information.

Identified the important variables required for churn analysis.

2. Data Cleaning & Preparation – Python

Data cleaning was performed using Python and Pandas.

Key activities included:

Checked missing values and duplicate records.

Identified 11 blank values in the TotalCharges column.

Verified that all 11 records belonged to customers with zero tenure.

Replaced those blank values with 0.0.

Converted TotalCharges into a numeric data type.

Verified customer ID uniqueness and final dataset consistency.

Final cleaned dataset: 7,043 records with no duplicate customer IDs.

3. Exploratory Data Analysis – Python

Performed exploratory analysis to understand customer behaviour and identify patterns associated with churn.

Areas explored included:

Overall churn distribution.

Customer tenure.

Monthly and total charges.

Contract types.

Payment methods.

Internet service types.

Online security and technical support.

Customer demographics and service subscriptions.

4. SQL Business Analysis

Used SQL queries to analyse customer segments and calculate business metrics.

The SQL analysis focused on:

Overall churn and retention rates.

Churn by contract type.

Churn across customer tenure groups.

Churn by payment method.

Internet service-based churn analysis.

Churn among customers with and without additional services.

Monthly charge and tenure comparisons between churned and retained customers.

Combined customer segment analysis.

5. Power BI Dashboard Development

Developed Power BI dashboards to communicate the analytical findings through visualisations and key performance indicators.

The dashboard analysis covers:

Customer overview and churn performance.

Churned and retained customer distribution.

Contract-based churn patterns.

Tenure-based churn trends.

Payment method analysis.

Internet service and additional service analysis.

Customer segment comparisons.

The dashboard is designed to help users understand customer churn patterns and explore the areas that may require retention attention.

6. Business Insights & Recommendations

The findings from Python, SQL, and Power BI were translated into business insights and practical recommendations.

Recommendations focus on:

Improving early-stage customer retention.

Reviewing month-to-month contract retention strategies.

Investigating electronic check payment-related churn patterns.

Improving customer experience for fiber-optic subscribers.

Promoting relevant support and security services.

Monitoring customer segments through retention KPIs.

Key Business Metrics

The analysis covers 7,043 telecom customers.

KPI

Result

Total Customers

7,043

Churned Customers

1,869

Retained Customers

5,174

Overall Churn Rate

26.54%

Overall Retention Rate

73.46%

Average Customer Tenure

32.37 Months

Average Monthly Charges

64.76

Key Business Insights

1. Contract Type

Contract Type

Churn Rate

Month-to-month

42.71%

One year

11.27%

Two year

2.83%

Month-to-month customers show substantially higher churn compared with customers on longer-term contracts.

2. Customer Tenure

Tenure Group

Churn Rate

0–12 Months

47.44%

13–24 Months

28.71%

25–48 Months

20.39%

49–72 Months

9.51%

Customers in the first year show the highest churn rate, highlighting the importance of early customer engagement and retention.

3. Payment Method

Payment Method

Churn Rate

Electronic Check

45.29%

Mailed Check

19.11%

Bank Transfer (Automatic)

16.71%

Credit Card (Automatic)

15.24%

Electronic check users have a comparatively higher churn rate than customers using automatic payment methods.

4. Internet Service

Internet Service

Churn Rate

Fiber Optic

41.89%

DSL

18.96%

No Internet Service

7.40%

Fiber-optic customers show higher churn, indicating an area that deserves further investigation.

5. Additional Services

Customers without certain additional services also show higher churn:

No Online Security: 41.77%

Online Security: 14.61%

No Tech Support: 41.64%

Tech Support: 15.17%

These patterns suggest that additional services may be associated with stronger customer retention. However, the analysis is descriptive and does not establish causation.

6. Customer Charge & Tenure Comparison

Metric

Churned Customers

Retained Customers

Average Monthly Charges

74.44

61.27

Average Tenure

17.98 Months

37.57 Months

Churned customers have higher average monthly charges and lower average tenure compared with retained customers.

7. Combined Customer Segment

Month-to-month customers using fiber-optic internet show a churn rate of 54.61%.

This combined segment is an important area for further customer retention investigation.

Business Recommendations

Based on the analytical findings, the following recommendations are proposed:

Strengthen Early Customer Retention: Introduce onboarding support and proactive engagement during the first 12 months.

Improve Month-to-Month Retention: Review contract flexibility, customer benefits, and long-term subscription incentives.

Investigate Electronic Check Churn: Understand payment-related customer friction and encourage convenient payment options where appropriate.

Review Fiber-Optic Customer Experience: Investigate service quality, pricing, customer complaints, and support experience.

Promote Additional Services: Evaluate relevant online security and technical support bundles for customers who may benefit from them.

Monitor High-Churn Segments: Track churn rates across contract, tenure, payment, and internet service categories.

Measure Retention Initiatives: Use retention KPIs and controlled experiments to evaluate whether proposed strategies improve customer retention.

Repository Structure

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
│   ├── 02_Business_Insights.pdf
│   ├── 03_Business_Recommendations.pdf
│   ├── 04_Dashboard_Explanation.pdf
│
└── README.md

Project Documentation

Detailed documentation is available in the 05_Project_Documentation folder.

Document

Description

Project Overview

Explains project objectives, dataset, tools, and methodology

Business Insights

Presents key findings and customer churn patterns

Business Recommendations

Provides actionable recommendations based on the analysis

Dashboard Explanation

Explains dashboard pages, visuals, KPIs, and interpretation

PDF Reports

Project Overview

Business Insights

Business Recommendations

Dashboard Explanation

Markdown Documentation

Project Overview

Business Insights

Business Recommendations

Dashboard Explanation

Important Notes & Limitations

This project uses historical telecom customer data.

The analysis identifies associations and patterns; it does not prove that a particular factor causes customer churn.

The identified customer segments should be treated as areas for further investigation, not as a validated predictive risk model.

The project does not implement a machine learning churn prediction model.

The dashboard files currently include a Power BI template (.pbit) and dashboard PDF. A standalone .pbix file is not included.

Charge values are presented in the dataset's numeric units; no currency symbol is assumed.

Business recommendations are analytical proposals and have not been validated through real-world retention experiments.

Final Project Outcome

This project demonstrates an end-to-end data analytics workflow by combining:

Data cleaning and preparation using Python.

Exploratory data analysis.

SQL-based business analysis.

Interactive dashboard development using Power BI.

Business insight generation.

Data-driven recommendations.

Professional project documentation.

The project helped develop practical skills in data preparation, analytical thinking, SQL querying, dashboard design, and communicating business findings.

Author

Ajay Sharma

Aspiring Data Analyst | Python | SQL | Power BI | Excel

LinkedIn: Ajay Sharma

GitHub: databyajay

If you find this project useful, feel free to explore the notebooks, SQL queries, dashboard files, and documentation.
