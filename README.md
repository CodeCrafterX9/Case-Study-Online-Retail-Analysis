
# Online Retail II – Customer Retention & Revenue Analysis

## Project Overview

This project analyses customer behaviour, retention, repeat purchases, revenue contribution, customer lifetime value (LTV), and churn using the Online Retail II dataset.

The objective is to identify customer retention patterns, understand repeat-purchase behaviour, evaluate customer segments, and generate actionable business insights to improve long-term customer engagement and revenue growth.

## Dataset

- **Dataset:** Online Retail II
- **Source:** UCI Machine Learning Repository
- **Time Period:** December 2009 – December 2010 (analysis snapshot)
- **Key Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Business Questions & Analysis

### A. Customer Retention Analysis

**Business Question:** How many customers return and make repeat purchases?

Key Metrics:
- Monthly cohort retention (M0–M12).
- Overall repeat-purchase rate.
- Average number of orders per customer.

**Visualizations**

**1. Cohort Retention Heatmap**

![Cohort Retention Heatmap](Charts/cohort_heatmap.png)

**2. Average Cohort Retention Curve**

![Average Cohort Retention Curve](Charts/Average%20Cohort%20Retention%20Curve.png)

### B. Time Between First and Second Purchases

**Business Question:** How long does it take for customers to place their second order?

Key Metrics:
- Median time between first and second orders.
- 75th percentile and 90th percentile.
- Percentage of repeat customers returning within 30, 60, and 90 days.

**Key Findings**

- Median time to second purchase: 31 days.
- 75th percentile: 87 days.
- 90th percentile: 159 days.
- 49.42% of repeat customers returned within 30 days.
- 66.17% returned within 60 days.
- 76.25% returned within 90 days.

### C. Customer Segmentation & Retention Analysis

**Business Question:** Which customer segments demonstrate better retention and repeat-purchase behaviour?

Customer segments analysed:

1. Geographical Segmentation – UK vs Non-UK.
2. First-Order Value – Low, Mid, and High.
3. Acquisition Season – Q4 vs Rest of Year.
4. Retail-like vs Wholesale-like Customers.

Metrics Compared:
- M1 Retention Rate.
- M3 Retention Rate.
- Second-Order Rate.
- Median Gap Between Orders.

**1. UK vs Non-UK Customer Retention**

![UK vs Non-UK Customer Retention](Charts/UK%20vs%20Non-UK%20Customer%20Retention%20Analysis.png)

**2. First-Order Value Segment Analysis**

![First Order Value Retention](Charts/First%20Order%20Value%20Segment%20%E2%80%93%20Retention%20Analysis.png)

**3. Acquisition Season Analysis**

![Acquisition Season Retention](Charts/Acquisition%20Season%20%E2%80%93%20Customer%20Retention%20Analysis.png)

**4. Retail-like vs Wholesale-like Analysis**

![Retail vs Wholesale Retention](Charts/Retail-like%20vs%20Wholesale-like%20Customer%20Retention.png)

### D. Revenue Retention & Customer Value

**Business Question:** How much revenue do customers generate over time, and how dependent is the business on existing customers?

Key Analysis:
- Cohort-wise cumulative revenue per customer.
- Monthly new vs returning customer revenue.
- Revenue contribution of the top 20% customers.

**1. Average Cumulative Revenue per Customer (LTV)**

![Average Cumulative Revenue per Customer](Charts/Average%20Cumulative%20Revenue%20per%20Customer.png)

**2. Monthly New vs Returning Customer Revenue**

![New vs Returning Revenue](Charts/Monthly%20New%20vs%20Returning%20Customer%20Revenue.png)

**3. Top 20% Customer Revenue Contribution**

![Top 20 Percent Revenue Contribution](Charts/Top%2020%20percent%20Customers%20Revenue%20Contribution.png)

### E. Customer Churn Analysis

**Business Question:** How many customers are Active, At-risk, or Churned?

Key Analysis:
- Defined churn threshold using the 90th percentile of the second-order gap.
- Calculated customer recency.
- Classified customers into Active, At-risk, and Churned categories.
- Used 12 December 2010 as the snapshot date.

**Customer Lifecycle Segmentation**

![Customer Lifecycle Segmentation](Charts/Customer%20Lifecycle%20Segmentation.png)

## Key Business Findings

- 4,383 unique customers were identified.
- 3,116 customers made at least two purchases.
- Overall repeat-purchase rate was 71.09%.
- Average orders per customer were 5.38.
- Median time between the first and second purchase was 31 days.
- Non-UK customers demonstrated a higher M1 retention rate than UK customers.
- High first-order-value customers showed stronger M1 retention.
- Q4-acquired customers had a shorter median gap between purchases.
- Bulk-sales customers demonstrated a higher second-order rate.
- Revenue analysis highlighted the contribution of returning customers and high-value customers.
- Customer lifecycle analysis helped identify customers requiring retention interventions.

## Business Recommendations

1. Introduce targeted follow-up campaigns within the first 30 days of purchase.
2. Develop loyalty programmes to encourage repeat purchases.
3. Create personalised retention campaigns for high-value customers.
4. Investigate customer inactivity to identify early churn signals.
5. Strengthen engagement strategies for customers acquired during seasonal periods.
6. Build separate marketing strategies for retail-like and wholesale-like customers.

## Project Structure

```text
Online-Retail-Analysis/
│
├── Charts/
│   ├── cohort_heatmap.png
│   ├── Average Cohort Retention Curve.png
│   ├── UK vs Non-UK Customer Retention Analysis.png
│   ├── First Order Value Segment – Retention Analysis.png
│   ├── Acquisition Season – Customer Retention Analysis.png
│   ├── Retail-like vs Wholesale-like Customer Retention.png
│   ├── Average Cumulative Revenue per Customer.png
│   ├── Monthly New vs Returning Customer Revenue.png
│   ├── Top 20 percent Customers Revenue Contribution.png
│   └── Customer Lifecycle Segmentation.png
│
└── Online_Retail_Analysis.ipynb
```
