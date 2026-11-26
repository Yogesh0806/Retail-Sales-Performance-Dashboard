# Retail Sales Performance Dashboard

## Project Overview
A one-page interactive Power BI dashboard for analyzing retail sales performance across regions, products, customers, stores, payment methods, and salespeople. The design will follow the supplied reference dashboard: a blue filter sidebar, KPI cards across the top, a central sales trend, regional sales, and three bottom visuals.

> **Dataset note:** This project uses synthetic practice data. It is not real company data.

## Dataset
**File:** `Retail_Sales_Analysis_Dataset.csv`  
**Rows:** 10,000 transactions  
**Columns:** 17  
**Date range:** January 1, 2023 – June 30, 2025

### Fields
| Column | Description |
|---|---|
| `Order_ID` | Unique order/transaction identifier |
| `Order_Date` | Date of transaction |
| `Customer_ID` | Customer identifier |
| `Customer_Type` | Retail, Wholesale, or Corporate |
| `Region` | Sales region |
| `City` | City associated with the transaction |
| `Store_Location` | Store name/location |
| `Category` | Product category |
| `Product` | Product name |
| `Quantity` | Units sold |
| `Unit_Price` | Unit price before discount |
| `Discount` | Discount rate applied (decimal, e.g. 0.10 = 10%) |
| `Sales` | Revenue after discount |
| `Cost` | Estimated product cost |
| `Profit` | Sales minus cost |
| `Payment_Method` | Payment method |
| `Salesperson` | Sales representative |

## Dashboard Goal
Create a single-page dashboard that answers:
- How much revenue and profit did the business generate?
- What is the profit margin and average order value?
- How are sales and profit trending over time?
- Which regions and products contribute most to sales?
- Which payment methods are most commonly used?
- Which salespeople perform best?
- How do results change by date, region, product, customer type, and location?

## Planned One-Page Layout
```text
┌────────────────┬──────────────────────────────────────────────────────────────┐
│ Blue filter    │ Retail Sales Dashboard                     Date range         │
│ sidebar       ├──────────────────────────────────────────────────────────────┤
│ Region        │ Total Sales | Total Profit | Margin | Orders | Avg Order Value│
│ Category      ├──────────────────────────────────────┬───────────────────────┤
│ Product       │ Monthly Sales & Profit Trend         │ Sales by Region       │
│ Customer Type ├───────────────────────────┬──────────┴───────────────────────┤
│ City/Location │ Product Sales             │ Payment Method | Salesperson Tbl │
└────────────────┴───────────────────────────┴─────────────────────────────────┘
```

## Build Plan

### Phase 1 — Import and inspect
1. Import the CSV into Power BI Desktop.
2. Review column names, data types, row count, and distinct values.
3. Confirm `Order_ID` uniqueness and check for blanks/errors.

### Phase 2 — Power Query cleaning
1. Set `Order_Date` to Date.
2. Set quantity to Whole Number and monetary fields to Decimal Number.
3. Confirm `Discount` is a decimal percentage and format it as Percentage later.
4. Check missing values, duplicates, invalid values, and category spelling consistency.
5. Keep a clean fact table named `FactSales`.

### Phase 3 — Data model
1. Create a calendar table (`DimDate`) covering the dataset date range.
2. Add Year, Quarter, Month Number, Month Name, and Year-Month fields.
3. Sort Month Name by Month Number and Year-Month chronologically.
4. Relate `DimDate[Date]` to `FactSales[Order_Date]` (one-to-many, single direction).
5. Use the fact table fields for the remaining slicers unless additional dimensions are needed.

### Phase 4 — DAX measures
Create and validate these measures:
- Total Sales
- Total Profit
- Profit Margin %
- Total Orders (distinct Order_ID)
- Average Order Value
- Total Quantity
- Sales by Month
- Profit by Month

### Phase 5 — Build visuals
1. KPI cards: Sales, Profit, Profit Margin, Orders, Average Order Value.
2. Line/area chart: monthly Sales and Profit trend.
3. Horizontal bar chart: Sales by Region.
4. Horizontal bar chart: Sales by Product.
5. Donut chart: Sales by Payment Method.
6. Matrix/table: Salesperson, Sales, Profit, Profit Margin; include total row.

### Phase 6 — Filters and interactions
Add slicers to the left sidebar:
- Region
- Category or Product
- Customer Type
- City / Store Location
- Date range (top-right)

Check visual interactions so slicers and charts filter the full report as intended.

### Phase 7 — Formatting and QA
1. Match the reference: blue sidebar, white visual cards, subtle shadows/borders, clean spacing.
2. Use consistent number formats (currency, percentage, compact units where appropriate).
3. Add dashboard title and subtitle.
4. Verify all measures against simple totals from the source data.
5. Test slicers, date range, cross-filtering, sorting, and tooltip behavior.
6. Save final `.pbix` and export a dashboard screenshot for the repository.

## Suggested Repository Structure
```text
Retail-Sales-Performance-Dashboard/
├── Dataset/
│   └── Retail_Sales_Analysis_Dataset.csv
├── PowerBI/
│   └── Retail_Sales_Performance_Dashboard.pbix
├── Screenshots/
│   └── dashboard.png
└── README.md
```

## Tools
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures and calculations)
- CSV dataset

## Status
- [x] Dataset prepared
- [ ] Data inspection and cleaning
- [ ] Date table and model
- [ ] DAX measures
- [ ] Visuals
- [ ] Slicers and interactions
- [ ] Final formatting and QA
- [ ] Publish repository artifacts
