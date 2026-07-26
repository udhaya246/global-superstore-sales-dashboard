# Global Superstore Sales Performance Dashboard

An Excel-based sales analysis of the Global Superstore dataset (51,290 order lines, 2012-2015), built to answer a single question with data instead of intuition: **where is this business actually making money, and where is it quietly bleeding it?**

## Overview

Global Superstore looks healthy on the surface — $12.64M in sales and consistent year-over-year growth. But top-line revenue hides a lot: some products, regions, and discount tiers are actively destroying margin while others carry the business. This project drills past the headline numbers into category, discount, shipping, regional, and customer-level detail to find exactly where that's happening, and what it would take to fix it.

## Business question

Where is the business winning, where is it quietly losing money, and what levers (discounting, shipping, region) explain the difference?

## Data

- **Source**: Global Superstore 2016 dataset — Orders, Returns, People, Customers, and Products tables
- **Scale**: 51,290 order lines · 25,728 orders · 17,415 unique customers · 3,788 unique products, spanning 2012-2015 across 19 markets (Africa, Asia Pacific, Europe, LATAM, USCA)
- **Tools**: Excel — PivotTables, PivotCharts, slicers, conditional formatting, and Excel's AI-assisted "Analyze Data" feature for rapid pivot generation

## Key insights

**Growth**
- $12.64M total sales generated $1.47M profit (11.6% margin), with revenue growth accelerating year over year: +18.5% (2013) → +27.2% (2014) → +26.3% (2015)
- Technology is the top category by both sales ($4.74M) and margin (14.0%); Consumer is the largest customer segment ($6.51M, 51% of sales)

**Profitability risk**
- Discounting past 20% destroys margin. Orders with no discount carry a 25.3% margin; the 21-30% discount band flips to a **-5.5% margin**, and every band above 20% loses money outright
- Tables is the only loss-making sub-category (-8.5% margin on $757K of sales), dragging down an otherwise profitable Furniture category
- Three regions post negative profit despite positive revenue: Western Africa, Western Asia, and Central Asia — a sign of unsustainable discounting or high shipping cost in those markets specifically
- Return rate sits at 4.19% of orders, with $525.9K in sales tied up in returned lines

**Concentration**
- Profit is concentrated: the top 10% of customers generate 26.2% of all profit, and the top 10% of products generate 72.3% of all product profit — meanwhile 677 products actively lose money

## Estimated business impact

Order lines discounted above 20% collectively lost approximately **$814.7K** in the 2012-2015 period (the combined negative profit across the 21-30%, 31-40%, 41-50%, and above-50% discount bands). That figure is the rough size of the opportunity a discount cap would recover — not a hard guarantee, but a concrete, data-backed number to take into a pricing conversation.

## Recommendations

1. **Cap discounts at 20%** on non-clearance orders — every band above this threshold is margin-negative, and this alone addresses the largest quantified loss in the dataset.
2. **Audit pricing and shipping cost structure** in Western Africa, Western Asia, and Central Asia — the only three regions where profit is negative despite positive sales.
3. **Reassess the Tables sub-category** specifically — it's the sole structurally unprofitable line within an otherwise healthy Furniture category, suggesting a cost or pricing issue isolated to that product line rather than a category-wide problem.

## Dashboard

![Dashboard screenshot](dashboard_screenshot.png)

*(Top to bottom: the interactive slicer-driven dashboard, supporting charts, and the full metrics summary. See `Global_Superstore_Sales_Dashboard.xlsx` for the live, filterable version.)*

## What's in the workbook

- **Sheet2** — interactive dashboard: total revenue, sales by category, yearly trend, department revenue, with Region/Category/Year slicers
- **Sheet1** — supporting charts: profit by sub-category, margin % by discount band, monthly seasonality, sales by market
- **Dashboard** — full metrics summary: KPIs, profitability by category/sub-category, market/segment/ship-mode breakdowns, region & manager scorecard, discount-impact analysis, yearly trend, monthly seasonality
- **Customers / Products** — customer and product profit concentration (Pareto) analysis
- **Orders / Returns / People** — underlying source tables

## Skills demonstrated

PivotTables & PivotCharts · interactive slicers · discount-band bucketing · Pareto/concentration analysis · regional and customer segmentation · margin and profitability analysis · AI-assisted analysis (Excel Analyze Data)

## How to explore it

1. Download `Global_Superstore_Sales_Dashboard.xlsx`
2. Open the **Sheet2** tab for the interactive view
3. Use the slicers to filter by Region, Category, or Year — every chart and KPI updates together
