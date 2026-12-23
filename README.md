# Supply Chain & Inventory Analysis

**Business analytics portfolio · Excel · Power BI · DAX**

## Project overview

Which products need replenishment, and where should a buyer look first? This analysis covers **15,000 unique products** in the workbook's `Cleaned_Data` table, using Excel and Power BI with DAX measures.

## Power BI dashboard

The two report pages below are actual Power BI exports rendered as lossless 8K UHD (7680 × 4320) PNGs. The interactive report includes category, supplier, warehouse and stock-status filters. These previews show the unfiltered dataset.

### 1. Executive overview

![Power BI executive overview: revenue, profit, margin, units sold, inventory value and performance comparisons](Supply_Chain_Inventory_Analysis_Dashboard.png)

### 2. Inventory, replenishment & shipping

![Power BI inventory overview: product counts, stock risk, warehouse and category comparisons, and shipping days by supplier](Supply_Chain_Inventory_Analysis_Inventory_Dashboard.png)

## Key metrics

| Metric | Value |
| --- | ---: |
| Revenue | ₹3.08 billion |
| Profit | ₹612.92 million |
| Profit margin (total profit / total revenue) | 19.92% |
| Units sold | 2,222,508 |
| Inventory value | ₹4.14 billion |
| Average shipping time | 5.50 days |

## Inventory findings

| Stock status | Products | Share |
| --- | ---: | ---: |
| Healthy stock | 12,008 | 80.05% |
| Reorder required | 2,960 | 19.73% |
| Out of stock | 32 | 0.21% |

**2,992 products (19.95%)** were either out of stock or flagged for reorder. Prioritize those products against units sold to identify shortages affecting high-demand items.

## Supplier and shipping performance

- Fashion led revenue and profit by category, with approximately ₹792.04 million in revenue and ₹157.85 million in profit.
- Supplier E recorded the highest revenue (₹630.68 million).
- Chennai had the largest count of at-risk products (625); Sports had the highest count by category (766).
- Average shipping time was 5.50 days; the report compares average shipping days across suppliers.

## Methodology

1. Imported the repository workbook's `Cleaned_Data` table (15,000 unique product records).
2. Calculated revenue, profit, weighted margin, inventory value, units sold, average shipping days and stock risk using DAX.
3. Built two interactive Power BI report pages with four filters. Verified totals against the source workbook and tested filtering.

## Project files

| File | Purpose |
| --- | --- |
| [Source Excel workbook](Supply_Chain_Inventory_Analysis.xlsx) | Cleaned data and original workbook analysis |
| [Executive overview](Supply_Chain_Inventory_Analysis_Dashboard.png) | Native Power BI export, 8K PNG |
| [Inventory, replenishment & shipping](Supply_Chain_Inventory_Analysis_Inventory_Dashboard.png) | Native Power BI export, 8K PNG |
| [Original business summary](Supply_Chain_Inventory_Analysis_Summary.docx) | Earlier project documentation; use the verified results above for this workbook |
