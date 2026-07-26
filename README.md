# Global Superstore Sales Performance Dashboard

An Excel-based sales analysis of the Global Superstore dataset (51,290 order lines, 2012-2015) covering revenue, profitability, discounting, shipping, and regional performance.

## Business question

Where is the business winning, where is it quietly losing money, and what levers (discounting, shipping, region) explain the difference?

## Data

- Source: Global Superstore 2016 dataset (Orders, Returns, People, Customers, Products)
- 51,290 order lines · 25,728 orders · 17,415 unique customers · 3,788 unique products
- Tools: Excel (PivotTables, PivotCharts, Excel's AI-assisted "Analyze Data" feature)

## Key insights

- **$12.64M** total sales generated **$1.47M** profit (11.6% margin) across the period, with revenue growth accelerating year over year: +18.5% (2013) → +27.2% (2014) → +26.3% (2015).
- **Discounting past 20% destroys margin.** Orders with no discount carry a 25.3% margin; the 21-30% discount band flips to a **-5.5% margin**, and every band above 20% loses money outright.
- **Tables is the only loss-making sub-category** (-8.5% margin on $757K of sales), dragging down an otherwise profitable Furniture category.
- **Three regions post negative profit despite positive revenue**: Western Africa, Western Asia, and Central Asia — a sign of unsustainable discounting or high shipping cost in those markets specifically.
- **Return rate sits at 4.19%** of orders, with $525.9K in sales tied up in returned lines.
- Technology is the top category by both sales ($4.74M) and margin (14.0%); Consumer is the largest customer segment ($6.51M, 51% of sales).
- **Profit is concentrated**: the top 10% of customers generate 26.2% of all profit, and the top 10% of products generate 72.3% of all product profit — 677 products actively lose money.

## Recommendation

Cap discounts at 20% on non-clearance orders, and audit pricing/shipping costs in the three loss-making regions before the next planning cycle — both are quantifiable, immediate margin-recovery actions rather than broad cost cutting.

## Dashboard

![Dashboard screenshot](dashboard_screenshot.png)

*(Top to bottom: the interactive slicer-driven dashboard, supporting charts, and the full metrics summary. See `Global_Superstore_Sales_Dashboard.xlsx` for the live, filterable version.)*

## What's in the workbook

- **Sheet2** — interactive dashboard: total revenue, sales by category, yearly trend, department revenue, with Region/Category/Year slicers
- **Sheet1** — supporting charts: profit by sub-category, margin % by discount band, monthly seasonality, sales by market
- **Dashboard** — full metrics summary: KPIs, profitability by category/sub-category, market/segment/ship-mode breakdowns, region & manager scorecard, discount-impact analysis, yearly trend, monthly seasonality
- **Customers / Products** — customer and product profit concentration (Pareto) analysis
- **Orders / Returns / People** — underlying source tables

## How to explore it

1. Download `Global_Superstore_Sales_Dashboard.xlsx`
2. Open the **Dashboard** tab
3. Use the slicers to filter by Region, Category, Year, or Segment — every chart and KPI updates together
