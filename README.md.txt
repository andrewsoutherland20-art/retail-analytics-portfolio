# Retail Analytics Portfolio (SQLite + SQL)

I built a small retail analytics project using SQLite to practice the full workflow: take raw retail data, clean it into consistent “analysis-ready” views, then answer real business questions with SQL (KPIs, trends over time, category/brand/product performance, customer repeat rate, and store rankings).  

All queries can be run in DB Browser for SQLite, and I saved proof of the results as screenshots + exported CSVs.

## What’s in this repo
- `retail_analytics.sqlite` — SQLite database file
- `sql/01_views_clean.sql` — creates cleaned views (standardized fields / cleaned columns)
- `sql/02_analysis_queries.sql` — KPI + insight queries used for analysis
- `screenshots/` — screenshots showing query outputs
- `outputs/` — exported CSV outputs of the same queries

## Tables and views
**Raw tables:** `Customers`, `Products`, `Sales`, `Stores`, `Exchange_Rates`  

**Cleaned views:**
- `v_customers_clean`
- `v_products_clean`
- `v_sales_clean`
- `v_stores_clean`
- `v_exchange_rates_clean`

**Main analysis view:**
- `v_fact_sales_usd` — joined fact table (sales + product details + customer/store keys) with revenue, cost, and gross profit calculated in USD.

## Key findings (from my SQL results)
### Overall performance
- 62,884 line items across 26,326 orders
- 11,887 unique customers
- 2,492 unique products sold
- **Total revenue:** $43,212,329.17  
- **Total gross profit:** $20,547,462.84  
- **Gross margin:** 47.55%

### Customer behavior
- **Repeat customers:** 7,272  
- **Repeat customer rate:** 61.18%

### Order size (AOV)
- **Average order value:** $1,641.43  
- **Min order value:** $0.95  
- **Max order value:** $17,930.50  

### Category performance (highlights)
- Computers leads category revenue at **$16,077,227.46** with a **50.09%** margin.
- Cell phones generates **$6,183,791.22** and has a **56.58%** margin.
- Home Appliances generates **$5,890,414.63** but margin is lower (**30.88%**).
- TV & Video stands out as a low-margin category (~**13.01%**) compared to the rest.

### Top brands by revenue (sample)
- Adventure Works — $8,154,530.86 revenue | 39.76% margin  
- Wide World Importers — $8,137,451.41 revenue | 53.23% margin  
- Contoso — $7,921,093.32 revenue | 43.55% margin  
- The Phone Company — $5,386,820.00 revenue | 56.76% margin  

## How to run it
1. Open `retail_analytics.sqlite` in DB Browser for SQLite  
2. Run `sql/01_views_clean.sql` (builds the cleaned views)  
3. Run `sql/02_analysis_queries.sql` (runs the KPI + insight queries)  
4. Check results in `screenshots/` and exported CSVs in `outputs/`

## Screenshots (proof of results)
- `00_db_structure_views.png`
- `01_fact_row_count.png`
- `02_kpis_overall.png`
- `03_revenue_by_month.png`
- `04_top_products.png`
- `05_top_brands.png`
- `06_category_performance.png`
- `07_repeat_customer_rate.png`
- `08_aov.png`
- `09_store_performance_top20_part1.png`
- `09_store_performance_top20_part2.png`
