# Task-2 — Superstore Sales Performance Dashboard | Datheon Internship

## 📗 Project Overview

This project is the part of my **Datheon Data Analytics & Power BI Internship**.

In this task, I used Power BI Desktop to clean superstore sales dataset. Now you have already know what is in the dataset if you looked at the Task-1, if not please go and see it first. I think you nail it right. In this, we are actually building charts and visuals using that data which helps clients and stakeholders to take informed decision.

## Business Objectives

- In Power BI, connect to the Superstore dataset, clean and model into a Star Schema
- Write and calculate key DAX mesures (KPIs)
- Create interactive visuals: KPI cards, explore different charts, and dynamic slicers
- Charts Type: Line, Bar, Column, Treemap, Pie/Donut, Waterfall and Matrix charts
- Export as .pbix and generate high-resolution .pdf report

## Tools & Technologies

- **Tools** – Power BI Desktop
- **Reports** – .pdf files
- **Dataset** – .csv files

## Dataset

**Source:** [Datheon Superstore Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)

The original dataset contains 10,800 rows and 21 columns.


## Project Structure

```text
Task-2_Superstore_Sales_Dashboard/
├── README.md
├── Superstore_Sales_Performance_DB.pbix
└── Superstore_Sales_Performance_DB.pdf
```


## Data Cleaning and Preparation Methods

Before starting the analysis, I performed the following steps to prepare data for analysis:
1. ETL/ELT dataset, Checked the dataset structure, column names and data types.
2. Identified the missing values and duplicate records.
3. Separate data into fact table and dimension tables to create Star Schema.
4. Create tables like `Fact Orders`, `Dim Customer`, `Dim Product`, `Dim Date` and `Dim Location`
5. 11 missing values will be retained in Postal Codes column.
6. Handling errors, drop duplicates and model a Star Schema.
7. Created additional required columns and measures.



## Visual Report Analysis

I built 2 page report and explore these charts for data storytelling:

- Line Chart or Area Chart — Monthly Sales Trend (in dollars):-
The sales remain relatively stable between **April & August** month (around **$0.14M-$0.16M**), it is gradually increases from the **September** month (**$0.31M**). The November month has the highest sales (**$0.35M**).
The sales fluctuate throughout the years but generally trend upward in **Q3 & Q4** every year.

- Shape Map — State-wise Sales Distribution:-
**California** is the strongest sales contributor (**darkest shade on the map**). West Coast and several East Coast states appear to generate higher revenue compared to central regions.

- Donut Chart — Top Sales by Product Category:-
**Technology** product is the top-performing category, contributing the highest revenue (**$0.84M**). Furniture and Office Supplies products contribute almost equally.

- Bar Chart — Top 5 best performing Customers:-
**Sean Miller** is the most valuable customer, generating approximately **31%** more sales than the second-ranked customer.

- Treemap Chart — Total Sales by Region:-
**West** region is the highest-performing region contributes approximately **68% more sales** than South.

- Waterfall Chart — Profit Margin % by Product Category:-
Technology products delivers the highest overall value. Labels, Paper, Envelopes, and Copiers are the most profitable products.

- Slicers or Filters:- Region, Customer Segment, Ship Mode and Date Range


**For More Details:**

- [Power BI Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-2_Superstore_Sales_Dashboard/Superstore_Sales_Performance_DB.pbix) — Download and open the report in Power BI Desktop to apply filters and slicers.

- [PDF Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-2_Superstore_Sales_Dashboard/Superstore_Sales_Performance_DB.pdf) — View report as .pdf format.


## Calculating KPIs or Business Executives
```dax
Total Sales = SUM('Fact Orders'[Sales])

Total Profit = SUM('Fact Orders'[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Total Orders = DISTINCTCOUNT('Dim Date'[Order ID])

YoY Sales Growth % = 
VAR CurrentYear = MAX('Dim Date'[Year])
VAR CurrentSales = [Total Sales]
VAR PreviousSales = 
    CALCULATE([Total Sales],
        FILTER(ALL('Dim Date'), 'Dim Date'[Year] = CurrentYear - 1)
    )
RETURN DIVIDE(CurrentSales - PreviousSales, PreviousSales)
```


## What I Learned

While building the dashboard and reports, I experience creating charts and building insights is not easy until and unless you study the dataset and understand business logic properly.

The business experienced strong growth from **2017 to 2018**, led by the West region, Technology products, and several high-value customers. While sales performance is strong, profitability issues within Furniture, Machines, and Supplies should be addressed to improve overall margins and long-term business performance.


## Acknowledgement

The Dataset and Internship task provided by [Datheon](https://www.datheon.in/).

This project has completed as a part of a project-based learning internship.