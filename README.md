# Retail Sales Performance Analysis

## Overview

This project analyzes 9,994 retail transaction line items from the Sample Superstore dataset (about $2.3M in sales) to identify sales, profitability, product, regional, and customer-segment trends. Data is loaded into MySQL with Python, analyzed with SQL, summarized in Excel, and presented in an interactive Tableau dashboard.

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/sana.kamirkar/viz/RetailSalesPerformanceDashboard_17831079640140/RetailSalesPerformanceDashboard)

## Objectives

- Analyze sales and profit trends over time.
- Identify top-performing products and categories.
- Compare regional and customer-segment performance.
- Evaluate the relationship between discounts and profitability.
- Build an interactive dashboard for business reporting.

## Tech Stack

- Python (Pandas, mysql-connector)
- SQL (MySQL)
- Microsoft Excel (SUMIFS, SUMIF, INDEX-MATCH, LARGE)
- Tableau
- Git & GitHub

## Dataset

**Sample Superstore Dataset**: 9,994 retail transaction line items (orders can contain several line items).

## Analysis Performed

### Python
- Standardized column names and converted order and ship dates to date types.
- Loaded the cleaned dataset into a MySQL table (`load_data.py`).
- Database credentials are read from a local `.env` file, which is not committed to the repository.

### SQL
- Analyzed monthly revenue and profit trends.
- Identified the top 10 products by revenue.
- Compared revenue and profit by region and customer segment.
- Analyzed the relationship between discount bands and profit.
- Evaluated year-over-year sales trends using CTEs and window functions (`LAG`).

### Excel
- Built formula-driven summary tables (SUMIFS, SUMIF) for sales by category, region, segment and month.
- Ranked the top 10 products using LARGE with INDEX-MATCH.
- Created a product-level sales aggregation sheet.

### Tableau
Built an interactive dashboard covering:

- Monthly sales trend
- Sales by category
- Sales by region
- Profit by segment
- Top 10 products

## Key Insights

- Technology generated the highest sales among the three categories.
- The West region recorded the highest overall sales.
- The Consumer segment generated the highest profit.
- Sales peaked during November.
- The top 10 products contributed approximately 10.65% of total revenue.
- Line items discounted above 40% lost about $99.6K in total (an average loss of $106.71 per line item), showing a strong negative relationship between heavy discounting and profit.
- Furniture earned only a 2.5% profit margin despite about $742K in sales.

## Business Recommendations

- Prioritize inventory and marketing for high-performing Technology products.
- Investigate the factors driving West-region performance and replicate successful strategies in weaker regions.
- Focus retention and loyalty initiatives on the Consumer segment.
- Plan inventory and staffing around the November sales peak.
- Introduce approval controls on discounts above 40%.
- Review pricing for Furniture, where margins are very low.
- Protect high-revenue products from stockouts and explore cross-selling opportunities.

## Project Structure

```text
Retail-Sales-Performance-Analysis/
├── DATA/
├── EXCEL/
├── PYTHON/
├── SCREENSHOTS/
├── SQL/
└── TABLEAU/
```

## Setup

1. Create a MySQL database and a `sales` table matching the dataset columns.
2. Create a `.env` file in the project root with `DB_HOST`, `DB_USER`, `DB_PASSWORD` and `DB_NAME`.
3. Run `python PYTHON/load_data.py` to load the data.
