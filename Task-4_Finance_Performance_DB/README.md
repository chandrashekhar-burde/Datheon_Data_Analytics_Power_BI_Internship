# Task-4 — Corporate Financial & Margin Performance Dashboard | Datheon Internship


## 📗 Project Overview

This project is the part of my **Datheon Data Analytics & Power BI Internship**.

I have successfully analyze and model the corporate financial statement telemetry data. Aslo construct corporate income statement and variance analyses by comparing the actual sales against budget targets across geographic segments, product lines, and manufacturing cost centers.

## Business Objectives

- Connect Microsoft Financial Sample dataset to the Power BI.
- Separate fact_table, dimension_table and create fact_budget table.
- Model income statement hierarchies (Gross Sales -> Discounts -> Net Sales -> COGS -> Profit).
- Calculate DAX measures for [Gross Profit %], [COGS Ratio], [Segment Margin] and [Variance Analysis].
- Build a waterfall chart showing revenue erosion through discounts and manufacturing expenses.
- Compare the actual sales with the budget target.
- Include interactive scenario forecasting sliders.


## Tools & Technologies

- **Tools** – Power BI Desktop
- **Reports** – .pdf files
- **Dataset** – .xlsx files

## Dataset

**Source:** [Datheon Financial Dataset](https://www.datheon.in/datasets/financial_sample.xlsx)

The original dataset contains 700 rows and 16 columns.


## Data Preprocessing and Preparation Methods

Before starting the analysis, I performed the following steps to prepare data for the analysis:
1. Checked the dataset structure, column names and data types.
2. Separate the data into fact table and dimension tables to create Star Schema.
3. Create tables like `Fact_finance`, `Fact_budget`, `Dim Country`, `Dim Product`, `Dim Date`, `Dim Segment` and `Dim DiscountBand`.
4. Create custom columns to calculate Budget Net Sales and Budget COGS.
5. Calculate essential DAX measures KPI, Variance analysis and Scenario forecasting.
6. Create Parameters for Variance analysis using Numeric range.


## Project Structure

```text
Task-4_Finance_Performance_DB/
├── dataset/
|   ├── financial_sample.xlsx
├── reports/
|   └── Finance_Performance_DB.pbix
|   └── Finance_Performance_DB.pdf
└── README.md
```


## Key Findings

| KPI | Value |
|---|---:|
| Total Gross Sales | **$127.93M** |
| Total Net Sales | **$118.73M** |
| Total Discount | **$9.21M** |
| Total Cost of Good Sale | **$101.83M** |
| Gross Profit | **$16.89M** |
| Gross Profit Margin % | **14.23%** |

## Visual Reports

I built a dashboard in Power BI to analyze corporate financial and margin performance:

- Clustered Column Chart — Quarterly Financial Performance Analysis:-
Quarterly **Net sales** showed significant growth, reaching a peak of **$29.8M** in **Q4 2014**. However, rising **COGS** continued to impact **Gross profitability** despite strong revenue performance.

- Bar Chart — Profit Margin by Business Segment:-
**Channel Partners** achieved the highest profit margin at **73.13%**, demonstrating strong profitability compared to other segments. In contrast, **Enterprise** recorded a negative margin of **-3.13%**, indicating the need for profitability improvement.

- Donut Chart — Budget COGS Ratio % by Segment:-
**Enterprise** recorded the highest COGS ratio at **98.45%**, while **Channel Partners** maintained the lowest at **25.65%**. The overall COGS ratio of **81.87%** highlights significant cost pressures across business segments.

- Matrix Chart — Corporate Income Statement:-
The company generated **$118.73M** in **Net sales** and **$16.89M** in **Gross profit**, achieving a **Gross profit margin** of **14.23%**. High **COGS** of **$101.83M** significantly reduced overall profitability, emphasizing the importance of cost optimization.

- Waterfall Chart — Revenue to Gross Profit Analysis:-
**Gross sales** of approximately **$128M** declined to **$17M** in gross profit after accounting for **$9M** in discounts and **$102M** in COGS. COGS represents the largest cost component, indicating substantial opportunities to improve operational cost efficiency.

- Slicers or Filters:- Product, Country, Discount Band, Volume Change %, Scenario Discount % and COGS Ratio %.


**For More Details:**

- [Power BI Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-4_Finance_Performance_DB/reports/Finance_Performance_DB.pbix) — Download and open the report in Power BI Desktop to apply filters and slicers.

- [PDF Report](https://github.com/chandrashekhar-burde/Datheon_Data_Analytics_Power_BI_Internship/blob/main/Task-4_Finance_Performance_DB/reports/Finance_Performance_DB.pdf) — View report as .pdf format.



## Calculating KPIs or DAX Measures

**DAX Queries for Finance_Measure:-**
```dax
Total Gross Sales = SUM(Fact_finance[Gross Sales])

Total Net Sales = SUM(Fact_finance[Net Sales])

Total Discount = SUM(Fact_finance[Discounts])

Discount Rate % = DIVIDE([Total Discount], [Total Gross Sales], 0)

Total COGS = SUM(Fact_finance[COGS])

COGS Ratio % = DIVIDE([Total COGS], [Total Net Sales], 0)

Gross Profit = [Total Net Sales] - [Total COGS]

Gross Profit % = DIVIDE([Gross Profit], [Total Net Sales], 0)

Segment Profit Share = DIVIDE([Gross Profit], CALCULATE([Gross Profit],ALL('Dim Segment'[Segment])),0)

Segment Margin % = DIVIDE([Gross Profit],[Total Net Sales], 0)
```


**DAX Queries for Budget_Measure:-**
```dax
Budget Gross Sales = SUM(Fact_budget[Budget Gross Sales])

Budget Net Sales = SUM(Fact_budget[Budget Net Sales])

Budget Discount = SUM(Fact_budget[Budget Discount])

Budget Discount Rate % = DIVIDE(Budget_Measure[Budget Discount],Budget_Measure[Budget Gross Sales], 0)

Budget COGS = SUM(Fact_budget[Budget COGS])

Budget COGS Ratio % = DIVIDE(Budget_Measure[Budget COGS], Budget_Measure[Budget Net Sales], 0)

Budget Profit = Budget_Measure[Budget Net Sales] - Budget_Measure[Budget COGS]
```


**DAX Queries for Income Statement Measure:-**
```dax
Income Statement = 
DATATABLE(
    "Particulars", STRING,
    "Sort Order", INTEGER,
    {
        {"Gross Sales", 1},
        {"Less: Discounts", 2},
        {"Net Sales", 3},
        {"Less: COGS", 4},
        {"Gross Profit", 5},
        {"Gross Profit %", 6}
    }
)

Income Statement Value = 
SWITCH(
    SELECTEDVALUE('Income Statement'[Particulars]),

    "Gross Sales", [Total Gross Sales],
    "Less: Discounts", -ABS([Total Discount]),
    "Net Sales", [Total Net Sales],
    "Less: COGS", -ABS([Total COGS]),
    "Gross Profit", [Gross Profit],
    "Gross Profit %", [Gross Profit %],

    BLANK()
)

-- In case the units and signs not showed on the visuals, apply the below DAX query after select format as "Dynamic" in the Measure tools.
SWITCH(
    SELECTEDVALUE('Income Statement'[Particulars]),
    "Gross Profit %", "0.00%",
    
    "$#,##0.00;($#,##0.00)"
)
```


**DAX Queries for Variance_Measure:-**
```dax
Net Sales Variance = [Total Net Sales] - Budget_Measure[Budget Net Sales]

Net Sales Variance % = DIVIDE([Net Sales Variance], Budget_Measure[Budget Net Sales], 0)

Profit Variance = [Gross Profit] - [Budget Profit]

Profit Variance % = DIVIDE([Profit Variance], [Budget Profit], 0)
```


**DAX Queries for Scenario_Measure forecasting:-**
```dax
Scenario Gross Sales = [Total Gross Sales] * (1 + 'Volume Change %'[Volume Change % Value])

Scenario Net Sales = Scenario_Measure[Scenario Gross Sales] * (1 - 'Scenario Discount %'[Scenario Discount % Value])

Scenario Profit = Scenario_Measure[Scenario Net Sales] * (1 - 'Scenario COGS Ratio %'[Scenario COGS Ratio % Value])

Scenario vs Actual Profit = [Scenario Profit] - [Gross Profit]

Scenario vs Budget Profit = [Scenario Profit] - [Budget Profit]
```


## What I Learned

By developing the dashboard, I gained a valuable experience in financial analysis, business intelligence, and data-driven decision-making. One of the major challenges was understanding financial business logic and translating complex financial concepts into meaningful Power BI calculations and visualizations.

Throughout this project, I developed several important skills:

1. **Financial Analysis:** Strengthened my understanding of financial KPIs, including gross sales, net sales, COGS, gross profit, and profit margins, and how they influence overall business performance.

2. **Budget Planning & Targeting:** Gained practical knowledge of budget assumptions, cost ratios, and financial targets to evaluate performance across different business segments.

3. **Variance Analysis:** Developed an understanding of comparing actual financial results with budgeted targets to identify performance gaps and assess favorable or unfavorable variances.

4. **Scenario Forecasting:** Explored what-if analysis to understand how changes in sales volume, discount rates, and COGS assumptions can influence projected revenue and profitability.

5. **Data Modeling & Power BI:** Improved my knowledge of dimensional data modeling, table relationships, financial measures, and interactive dashboard development.

6. **Analytical Thinking:** Enhanced my ability to interpret financial trends, identify profitability challenges, and transform complex financial data into actionable business insights.

Overall, this project helped me move beyond creating visualizations toward understanding the financial logic behind business performance. It strengthened my analytical thinking, problem-solving abilities, and confidence in using Power BI to support financial decision-making.


## Acknowledgement

The Dataset and Internship task provided by [Datheon](https://www.datheon.in/).

This project has completed as a part of a project-based learning internship.