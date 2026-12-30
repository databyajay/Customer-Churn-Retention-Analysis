
# Customer Churn & Retention Analysis
## SQL Analysis – Business Findings & Recommendations

### 1. Project Overview

This project analyzes customer churn patterns using the IBM Telco Customer Churn dataset.

The objective is to identify customer segments with higher churn rates and develop data-driven business recommendations to improve customer retention.

**Tools Used:** Python, Pandas, SQL (SQLite), Google Colab

**Dataset Size:** 7,043 customers and 21 columns.

---

### 2. Overall Business Metrics

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Overall Churn Rate | 26.54% |
| Retention Rate | 73.46% |

---

### 3. Key Business Findings

**1. Contract Analysis**
- Month-to-month contracts have a churn rate of 42.71%.
- Two-year contracts have a churn rate of 2.83%.

**2. Payment Method Analysis**
- Electronic check users have the highest churn rate at 45.29%.
- Automatic credit card users have the lowest rate at 15.24%.

**3. Tenure Analysis**
- Customers with 0–12 months of tenure have a churn rate of 47.44%.
- Customers with 49–72 months of tenure have a churn rate of 9.51%.

**4. Internet Service Analysis**
- Fiber optic customers show a churn rate of 41.89%.
- Customers without internet service show a churn rate of 7.40%.

**5. Monthly Charges Analysis**
- Churned customers have average monthly charges of 74.44.
- Retained customers have average monthly charges of 61.27.
- Average tenure is lower among churned customers.

**6. Additional Services Analysis**
- Customers without Online Security have a churn rate of 41.77%.
- Customers without Tech Support have a churn rate of 41.64%.

**7. Customer Segment Analysis**
- Month-to-month customers using Fiber optic have the highest combined segment churn rate at 54.61%.

**8. Paperless Billing Analysis**
- Paperless billing customers show a churn rate of 33.57%.
- Non-paperless billing customers show a churn rate of 16.33%.

---

### 4. Business Recommendations

1. Improve onboarding and customer engagement during the first year.
2. Encourage long-term contracts through suitable offers and benefits.
3. Investigate pricing, service quality, and satisfaction among Fiber optic customers.
4. Promote Online Security and Tech Support through relevant service packages.
5. Review electronic check payment experience and payment convenience.
6. Prioritize month-to-month Fiber optic customers for retention campaigns.
7. Improve billing communication and customer support.

---

### 5. Final Conclusion

The SQL analysis identified several customer segments associated with higher churn, particularly customers on month-to-month contracts, customers with shorter tenure, and month-to-month Fiber optic users.

These findings can help businesses develop targeted customer retention strategies and improve customer experience.

**Note:** The analysis identifies associations and patterns in the dataset. It does not establish that individual factors directly cause customer churn.

---

### 6. Project Deliverables

- Customer_Churn_SQL_Analysis_Final.ipynb
- Customer_Churn_Analysis.sql
- SQL_Analysis_Results.md

---
**Project:** Customer Churn & Retention Analysis
