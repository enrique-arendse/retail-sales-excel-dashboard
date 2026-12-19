# Retail Sales Analytics Dashboard (Excel)

An interactive Excel dashboard that analyses 1,000 retail transactions to answer core business questions about revenue, customers and product performance.

![Retail Sales Analytics dashboard](images/dashboard.png)

## Overview

This is my first end-to-end data analysis project in Excel. Starting from a cleaned transaction dataset, I engineered a new field, built pivot tables to answer a set of business questions, and combined the results into a single interactive dashboard with slicers and KPI cards.

**Skills demonstrated:** data preparation, feature engineering, pivot tables and pivot charts, slicers and timelines, KPI design, dashboard layout, and communicating findings.

## Business questions

1. What is the total revenue, and how much does the average transaction bring in?
2. How many units were sold?
3. How does revenue differ between **male and female** customers?
4. Which **product categories** generate the most revenue?
5. Which **age groups** spend the most?
6. How does revenue change **month by month**, and when are the peaks and dips?

## Key findings

| Metric | Result |
|---|---|
| Total revenue | **R456 000** across 1,000 transactions |
| Average transaction value | **R456** |
| Units sold | **2 514** (about 2.5 units per transaction) |
| Top category | Electronics, **R156 905**, closely followed by Clothing (R155 580) |
| Weakest category | Beauty, **R143 515**, about 8.5% below Electronics |
| Top age group | 46-55, **R100 690** |
| Lowest age group | 56+, **R80 410** |
| Gender split | Female **51%** (R232 840), Male **49%** (R223 160) |
| Peak month | **May**, R53 150 |
| Lowest month | **September**, R23 620 |

**What this suggests**

- Revenue is spread fairly evenly across categories, age groups and genders, so no single segment drives the business.
- Beauty is the clearest opportunity: it trails the other two categories by about R12 000 to R13 400.
- Sales are seasonal. May, October and December are strong, while September is the weakest month, so promotions and stock planning could target that gap.

## Dataset

- **Source:** [Retail Sales Dataset on Kaggle](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset) by Mohammad Talib
- **Size:** 1,000 rows, covering 1 January 2023 to 1 January 2024 (998 transactions fall in 2023)
- **Columns:** Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount
- **Added by me:** `Age Group` (18-25, 26-35, 36-45, 46-55, 56+), created with a nested `IF` formula on the Age column

**Notes and limitations**

- The dataset was already cleaned when downloaded, so this project focuses on analysis and visualisation rather than data cleaning.
- It is a synthetic dataset, so the findings show analytical technique rather than conclusions about a real business.
- The source data has no currency. Values are displayed in South African Rand (R) for presentation.
- Dashboard totals cover all periods. Two transactions fall on 1 January 2024, so selecting 2023 only in the date timeline gives R454 470 revenue and 2 510 units.

## Workbook structure

| Sheet | Contents |
|---|---|
| `Raw Data` | The transaction dataset plus the added `Age Group` column |
| `Analysis` | Pivot tables behind each chart and KPI |
| `Dashboard` | Final dashboard with slicers (Date, Age Group, Gender, Product Category), KPI cards and four charts |

## How to use

1. Download `Retail_Sales_Dashboard.xlsx` from this repository.
2. Open it in Microsoft Excel (desktop version recommended, since slicers and timelines are not fully supported in Excel for the web).
3. Go to the **Dashboard** sheet and use the slicers to filter by date, age group, gender and product category.

## Repository structure

```
retail-sales-excel-dashboard/
├── README.md
├── Retail_Sales_Dashboard.xlsx
└── images/
    └── dashboard.png
```

## Tools

Microsoft Excel: pivot tables, pivot charts, slicers, timeline, conditional formulas, and custom number formats.

## Next steps

- Repeat the analysis in Power BI and compare the two approaches.
- Add a day-of-week and price-band analysis.
- Work with a messy dataset to show data cleaning as well as analysis.

## Author

**Enrique Arendse**
[LinkedIn](https://www.linkedin.com/in/enrique-arendse) · [GitHub](https://github.com/enrique-arendse) · enriquearendse031@gmail.com
