# Task-1 — Superstore Retail Sales EDA | Datheon Internship

## 📗 Project Overview

This project is the part of my **Datheon Data Analytics & Power BI Internship**.

I cleaned the raw superstore sales dataset provided during the internship, find and handle missing values, performing neccessay exploratory data analysis, and build charts to represent business insights. I learned so many things while working on this project. It also helps me strengthen my coding, analysing and visualising skills to next level.

## Business Objectives

- Handle null values, parse order and sales dates, and extract Year-Month data
- Add necessary column and calculate atleast five executive takeaways (KPIs)
- Group by Product Category, Region, and Customer Segment to compute aggregate Sales & Profit.
- Analyze customer purchase volume, monthly seasonality, category-wise revenue, and discount sensitivity using Python (Pandas/Seaborn)
- Plot monthly sales velocity and discount-vs-profit scatter plots.
- Document meaningful business observations in Markdown.

## Tools & Technologies

- **Language** – Python or Jupyter Notebook
- **Libraries** – Pandas, Numpy, Matplotlib, and Seaborn
- **Reports** – .PNG files
- **Dataset** – .CSV files

## Dataset

**Source:** [Datheon Superstore Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)

The original dataset contains 10,800 rows and 21 columns.

After cleaning and filtering the dataset, I analyze:
- Number of raw entries in the original dataset: **10,800**
- Number of valid orders after cleaning in the dataset: **9,994**
- Invalid sales records in the dataset: **806**
- Number of duplicate sales entries removed: **0**
- Remaining actual sales records: **9,994**
- Number of unique orders: **5,009**
- Number of unique customers: **793**
- Missing postal codes retained: **11**
- Date Range (time period): **2015-01-03 to 2018-12-30**


## Data Cleaning and Preparation Methods

Before starting the analysis, I performed the following steps to prepare data for analysis:
1. Checked the dataset structure, column names and data types.
2. Identified the missing values and duplicate records.
3. Handle missing values to extract the valid sales records properly.
4. Parsed Order Date and Ship Date into datetime format properly to eliminate too much null Order Date.
5. Retained 11 missing values in Postal Codes column because they will still useful for the geographical analysis.
6. Created additional required columns like Year, Year-Month, Calender Month & Profit Margin.

## Analysis Performed

After data cleaning and preparing, I explored these areas to analyse actual reports:
- Overall Sales and Profit Performance
- Monthly Sales Trend Performance
- Sales and Profit by Product Category
- Sales and Profit by Customer Segment
- Distribution Region Business Performance
- Customer purchase volume
- Discount vs. Profit Sensitivity
- Annual Sales Performance

## Visual Reports

I built charts using Matplotlib and Seaborn to eplore:
- Monthly Sales Trends
- Total Sales by Calender Month
- Sales and Profit by Product Category
- Customer Segment Profit Margin
- Sales by Distribution Region
- Discount vs. Profit Performance
- Aggregate Profit Margin by Discount


## Calculating KPIs or Business Executives
```dax
total_sales = orders["Sales"].sum()

total_profit = orders["Profit"].sum()

profit_margin = total_profit / total_sales

unique_orders = orders["Order ID"].nunique()

unique_customers = orders["Customer ID"].nunique()
```

## Project Structure

```text
Task-1_Superstore_Sales_EDA/
├── dataset/
|   ├── raw_data/
|   └── clean_data/
├── notebook/
|   └── task-1.ipynb/
├── reports/
└── README.md
```

## Limitations

- The dataset contains historical sales data ranging from 2015 to 2018.
- Missing Postal Codes are retained, they are not used to estimate geographical region.
- Multiple products can be belong to one order, distinct orders use `"Order ID".nunique()`.
- Dates are parsed in **`%d/%m/%Y`** format. After parsing dates there were around 6K of sales records are null count because of inconsistent dates.
- So, we parsed dates in `mixed` format. It prevents reducing the huge amount of sales records to became null.
- The dataset does not specify its currency in sales amount, so I assume that sales in dollars ($).

## What I Learned

Throughout this project, I strengthen my analytical skills using Python and its libraries to clean, explore, visualize data, etc. to generate meaningful business reports. I learned how to work on real-world data, calculate business metrics and generate business insights.

I gained a better understanding of grouping data, calculating KPIs, working with dates and creating visualisations.

The biggest thing that I learned from the project, **high sales do not always mean high profit**. Looking at different categories, distribution regions and discount levels helped me understand how data analysts can identify business problems and help them make better decisions.


## Acknowledgement

The Dataset and Internship task provided by [Datheon](https://www.datheon.in/).

This project has completed as a part of a project-based learning internship.