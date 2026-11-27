# AdventureWorks Sales, Profitability & Customer Analytics Dashboard

An end-to-end **Microsoft Power BI** business intelligence solution analyzing sales performance, product returns, regional distribution, pricing scenarios, and customer behavior across the **AdventureWorks** dataset.

## Executive Highlights
- **Revenue & Profitability:** **$24.9M** total revenue and **$10.5M** total profit across **25.2K** orders, with a **2.2%** overall return rate.
- **Customer Base:** **17.4K** unique customers generating **$1,431** average revenue per customer, segmented across income levels and occupations (including tracking segment leaders such as Skilled Manual in 2022).
- **Interactive Scenario Modeling:** Dynamic **Price Adjustment (%)** simulation (`-100%` to `+100%` via `GENERATESERIES`) comparing base vs. adjusted revenue and profit alongside monthly order, revenue, and profit targets.

## Data Model & Architecture
The model follows a relational lookup design centered around two fact tables and multiple dimension/lookup tables:
- **Fact Tables:** `Sales Data`, `Returns Data`
- **Dimension / Lookup Tables:** `Calendar Lookup` (daily grain), `Customer Lookup`, `Territory Lookup`, `Product Lookup`, `Product Subcategories Lookup`, `Product Categories Lookup`
- **Parameter Table:** `Price Adjustment (%)` (`GENERATESERIES` + `SELECTEDVALUE`)

*(Report pages share the underlying semantic model rather than duplicating tables across layouts.)*

## Key DAX Capabilities (`dax/measures.dax`)
- **Core & Iterator Metrics:** `Total Revenue`, `Total Cost`, `Total Profit` (`SUMX` with `RELATED`), `Return Rate` (`DIVIDE` with zero/no-return handling).
- **Time Intelligence & Rolling Windows:** `YTD Revenue` (`DATESYTD`), `Previous Month Revenue / Orders / Profit / Returns` (`DATEADD`), `10-day Rolling Revenue`, and `90-day Rolling Profit` (`DATESINPERIOD`).
- **Benchmarks & Share of Total:** `Revenue Target`, `Order Target`, `Profit Target` (110% of prior month), target gap measures, and `% of All Orders` / `% of All Returns` (`ALL`).
- **Context-Safe Detail Measures:** `HASONEVALUE`-guarded customer detail measures (`Total Orders (Customer Details)`, `Total Revenue (Customer Detail)`, `Full Name (Customer Detail)`).
- **What-If Pricing:** `Adjusted Price`, `Adjusted Revenue`, and `Adjusted Profit`.

## Dashboard Walkthrough
> Replace the image paths below with your exported PNGs inside `screenshots/`.

### 1. Executive Overview & Product Performance
Tracks headline KPIs (`$24.9M` revenue, `$10.5M` profit, `25.2K` orders, `2.2%` return rate), revenue trends, category order volume, monthly deltas, and top products (such as *Fender Set - Mountain* and *Sport-100 Helmet* variants).
![Executive Overview](screenshots/01-executive-overview.png)

### 2. Regional Sales Distribution
Maps geographic performance across North America, Europe, and Australia.
![Regional Performance](screenshots/02-regional-performance.png)

### 3. Product Targets & Price Adjustment Simulation
Evaluates product-level gauges against targets, compares `Total Profit` vs. `Adjusted Profit` under interactive `Price Adjustment (%)` changes, and supports metric selection.
![Product Scenario Analysis](screenshots/03-product-scenario-analysis.png)

### 4. Customer Segmentation & Top Customers
Analyzes `17.4K` unique customers and `$1,431` average revenue per customer by income level, occupation, and top-performing customers.
![Customer Insights](screenshots/04-customer-insights.png)

## How to View
1. **Quick View (No Power BI required):** Open [`report/AdventureWorks-Report.pdf`](report/AdventureWorks-Report.pdf) or browse the screenshots above.
2. **Interactive Model:** Download [`report/AdventureWorks-Report.pbix`](report/AdventureWorks-Report.pbix) and open it in **Power BI Desktop** to explore slicers, cross-filtering, relationships, and DAX measures.
