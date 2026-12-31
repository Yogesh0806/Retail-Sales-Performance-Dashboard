# RetailPulse — Retail Intelligence & Performance Analytics

An interactive, single-page Power BI dashboard built to explore retail sales, profitability, regional performance, product contribution, payment preferences, and salesperson results.


![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoftpowerpoint&logoColor=white)
![Microsoft Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-1E3A8A?style=for-the-badge)


## Dashboard Preview

![RetailPulse dashboard preview](preview/Retail.png)

**Dashboard file:** [`dashboard/RetailPulse.pbix`](dashboard/RetailPulse.pbix)

## Business Objective

RetailPulse brings key retail performance indicators into one report so that users can quickly assess business performance and investigate results through interactive filters.

The dashboard is designed to answer questions such as:

- What are the overall revenue, profit, profit margin, order count, and average order value?
- How does sales performance change over time?
- Which regions and products contribute the most revenue?
- How is revenue distributed across payment methods?
- How do salespeople compare in terms of sales, profit, order volume, and margin?
- How do these results change when users filter by date, city, region, product category, or customer type?

## Actual Dashboard Output

The completed report contains the following headline results from the full dataset:

| KPI | Result |
|---|---:|
| Total Sales | **$9,730,847.75** |
| Total Profit | **$2,004,099** |
| Profit Margin | **20.60%** |
| Total Orders | **10,000** |
| Average Order Value | **$973.08** |

*The dashboard's KPI cards may use compact display units (for example, $10M and 2M). The table above records the more precise totals shown by the underlying report data.*

### Report Components

| Dashboard component | What it shows |
|---|---|
| KPI cards | Total Sales, Profit Margin, Total Orders, Total Profit, and Average Order Value |
| Monthly Sales Trend | Sales movement over the reporting period |
| Regional Sales Performance | Sales comparison across five regions |
| Product-wise Sales | Revenue contribution by product |
| Payment Distribution | Sales distribution across payment methods |
| Salesperson Performance | Salesperson-level orders, profit, sales, and profit margin |
| Interactive slicers | Date, City, Region, Category, and Customer Type |

## Dataset

**File:** `Dataset/Retail_Sales_Analysis_Dataset.csv`

| Dataset detail | Value |
|---|---:|
| Records | 10,000 transactions |
| Columns | 17 |
| Reporting period | 1 January 2023 – 30 June 2025 |
| Regions | 5 |
| Product categories | 3 |
| Products | 13 |
| Customer types | 3 |
| Payment methods | 5 |
| Salespeople | 8 |

### Data Dictionary

| Field | Description |
|---|---|
| `Order_ID` | Unique order identifier |
| `Order_Date` | Transaction date |
| `Customer_ID` | Customer identifier |
| `Customer_Type` | Retail, Wholesale, or Corporate |
| `Region` | Sales region |
| `City` | City associated with the transaction |
| `Store_Location` | Store location |
| `Category` | Product category |
| `Product` | Product name |
| `Quantity` | Units purchased |
| `Unit_Price` | Price per unit before discount |
| `Discount` | Discount rate stored as a decimal (for example, `0.10` = 10%) |
| `Sales` | Revenue after discount |
| `Cost` | Estimated product cost |
| `Profit` | Sales less cost |
| `Payment_Method` | Payment method used |
| `Salesperson` | Sales representative |

## Data Model & Measures

The report uses a sales fact table and a dedicated calendar table for time-based analysis.

- **Fact table:** `Fact_Retail_Sales`
- **Date table:** `Dim_Date`
- **Relationship:** `Dim_Date[Date]` → `Fact_Retail_Sales[Order_Date]` (one-to-many, single-direction filtering)
- **Measures table:** `DAX Measures`

Core DAX measures:

```dax
Total Sales =
SUM(Fact_Retail_Sales[Sales])

Total Profit =
SUM(Fact_Retail_Sales[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Total Orders =
DISTINCTCOUNT(Fact_Retail_Sales[Order_ID])

Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

## Tools & Techniques

- **Power BI Desktop** — report development and interactive visualization
- **Power Query** — data import, profiling, type handling, and preparation
- **DAX** — KPI calculations and business measures
- **Data modeling** — fact table, calendar table, and date relationship
- **Data visualization** — KPI cards, trend chart, horizontal bar charts, donut chart, and performance table

## Repository Structure

```text
Retail Sales Performance Dashboard/
├── dashboard/
│   └── RetailPulse.pbix
├── Dataset/
│   └── Retail_Sales_Analysis_Dataset.csv
├── preview/
│   ├── retail_logo.png
│   └── Retail.png
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `dashboard/RetailPulse.pbix` using Power BI Desktop.
3. If Power BI prompts for the source file location, point it to `Dataset/Retail_Sales_Analysis_Dataset.csv`.
4. Refresh the report if required.
5. Use the slicers to explore performance by date, city, region, category, and customer type.

## Project Status

- [x] Synthetic retail dataset prepared
- [x] Data imported and prepared in Power Query
- [x] Date table and relationship created
- [x] Core DAX measures created
- [x] Single-page dashboard developed
- [x] KPI cards and analytical visuals added
- [x] Interactive slicers added
- [x] Dashboard preview and Power BI file organized in the repository

## Notes

- All financial figures are expressed in the dataset's reporting currency and displayed with `$` formatting in the report.
- The dataset is synthetic; results should be interpreted as a demonstration of analytical and dashboard-building skills, not as real-world business findings.
- The report is intended as a portfolio project demonstrating data preparation, modeling, DAX, and Power BI visualization.

**##👨‍💻 Author**
**Yogesh Yadav**

 Data Analyst | Power BI Developer | Python | SQL | Data Visualization
