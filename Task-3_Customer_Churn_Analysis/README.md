# Task-3 — Customer Cohort & Churn Analytics | Datheon Internship

## 📗 Project Overview

This project is the part of my **Datheon Data Analytics & Power BI Internship**.

I have successfully analyze telecom/SaaS customer retention behavior using the IBM Telco Churn dataset. Segment the customers by contract vintage, payment methods, and monthly charges to compute retention curves and churn probability.

## Business Objectives

- Load the Telco Churn dataset.
- Calculate Churn Rate or essential DAX measures.
- Group customers into tenure cohorts (e.g. 0-12 months, 13-24 months, etc.) and contract types.
- Identify high-risk segments by Internet Service without Tech Support.
- Build a churn heatmap or Power BI report visualizing churn by service tier.
- Document meaningful business observations in Markdown.


## Tools & Technologies

- **Tools** – Power BI Desktop
- **Reports** – .pdf files
- **Dataset** – .csv files

## Dataset

**Source:** [Datheon IBM Telco Churn Dataset](https://www.datheon.in/datasets/telco_customer_churn.csv)

The original dataset contains 7043 rows and 21 columns. The dataset are already clean but the several columns containing categorical data (e.g. "No Phone Service", "No Internet Service", etc.), so I replace them into simply "No" to reduce errors.


## Data Preprocessing and Preparation Methods

Before starting the analysis, I performed the following steps to prepare data for analysis:
1. Checked the dataset structure, column names and data types.
2. Replace values (e.g. "No Phone Service", "No Internet Service", etc.) with "No".
3. Add columns like Charge Band and Tenure Group using conditional formatting.
4. Calculate necessary DAX measures to find KPIs.


## Project Structure

```text
Task-3_Customer_Churn_Analysis/
├── dataset/
|   ├── telco_customer_churn.csv
├── reports/
|   └── Customer_Churn_Analysis.pbix
|   └── Customer_Churn_Analysis.pdf
└── README.md
```


## Key Findings

| KPI | Value |
|---|---|
| Total Customers | **7,043** |
| Churned Customers | **1,869** |
| Retained Customers | **5,174** |
| Churn Rate | **26.54%** |
| Retention Rate | **73.46%** |

## Visual Reports

I built a dashboard in Power BI to analyze cohort customer and churn behavior:

- Scatter Plot — Churn Rate prediction by Charges, Payment Method and Internet Service:-
**Fiber Optic** customers paying via **Electronic Check** have the highest churn rate (**53.23%**), with an average total charge of **2,485.43** despite representing a large segment. This is the most critical and high-risk churn segment.

- Clustered Column Chart — Churn Rate and Retention Rate by Charge Band:-
Customers with monthly charges between **71–100** have the highest churn rate (**37.82%**). Churn decreases as charges move toward lower bands, **Under 40** charge band has the strongest retention rate (**88.36%**).

- Clustered Bar Chart — Churn Rate and Retention Rate by Payment Method:-
Customers using **Electronic Check** are far more likely to churn than any other payment-method segment. Customers enrolled in **automatic payment methods** exhibit the highest retention levels.

- Donut Chart — Churned Customer by Internet Service:-
The **Fiber Optic** internet service has the highest churned customers (**1,297**) out of total **1,869** churned customers. It is the most important segment for retention efforts.

- Matrix Chart — Cohort Retention Matrix:-
**Two-Year** contract customers achieve exceptional retention, ranging from **96% to 100%**, while **Month-to-Month** contract customers has the lowest retention rate **48.65%** in **0-12 Months** tenure group. The upward and downward arrow helps predict which tenure group go upward or downward by contract with future data if available.

- Matrix Chart — Churn Rate by Internet Service, Tech Support and Contract:-
The **Fiber Optic** customers without **Tech Support** on **Month-to-Month** contracts representing highest churn rate (**57.52%**). Adding **Tech Support** reduces churn among **Fiber Optic** customers from **57.52% to 38.86%**. For **DSL** customers, churn drops from **35.86% to 22.71%** when **Tech Support** is available.

- Slicers or Filters:- Contract type and Gender


**For More Details:**

- [Power BI Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-3_Customer_Churn_Analysis/reports/Customer_Churn_Analysis.pbix) — Download and open the report in Power BI Desktop to apply filters and slicers.

- [PDF Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-3_Customer_Churn_Analysis/reports/Customer_Churn_Analysis.pdf) — View report as .pdf format.



## Calculating KPIs or DAX Measures
```dax
Total Customers = DISTINCTCOUNT(telco_customer_churn[customerID])

Churned Customers = CALCULATE(COUNTROWS(telco_customer_churn), telco_customer_churn[Churn] = "Yes")

Retained Customers = CALCULATE(COUNTROWS(telco_customer_churn), telco_customer_churn[Churn] = "No")

Churn Rate % = DIVIDE([Churned Customers],[Total Customers],0)

Retention Rate = DIVIDE([Retained Customers],[Total Customers],0)
```


## What I Learned

After creating the report in Power BI I analyse, Customer churn is primarily driven by Fiber Optic subscribers on Month-to-Month contracts who pay through Electronic Check and lack Tech Support.

By increasing contract commitments, promoting AutoPay adoption, and improving support engagement may offer the greatest opportunities to improve retention.


## Acknowledgement

The Dataset and Internship task provided by [Datheon](https://www.datheon.in/).

This project has completed as a part of a project-based learning internship.