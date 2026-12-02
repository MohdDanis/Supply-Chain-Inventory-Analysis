# Supply Chain & Inventory Analysis

Which products need replenishment, and where should a buyer look first? I analyzed inventory status, unit sales, supplier performance, and shipping times across **21,726 products** using Excel and Power BI with DAX measures.

![Supply chain dashboard showing stock status, top-selling products, supplier performance, and shipping times](Supply_Chain_Inventory_Analysis_Dashboard.png)

## Inventory findings

| Stock status | Share of products |
| --- | ---: |
| Healthy | 58.1% |
| Reorder required | 29.3% |
| Out of stock | 12.6% |

**41.9% of products** were either out of stock or flagged for reorder. A practical starting point for replenishment is to check those products against the best sellers by units sold. This gives buyers a way to prioritize shortages affecting the fastest-moving items.

## Supplier and shipping performance

- Electronics led the categories with approximately ₹8.7 billion in revenue and ₹1.73 billion in profit.
- Supplier_19 accounted for approximately ₹4.8 billion in revenue and ₹0.83 billion in profit, the highest supplier contribution on both measures.
- Average shipping time was 3.76 days across the dataset. The dashboard groups sales by shipping time so readers can examine how order volume varies with delivery speed.

[Explore the workbook](Supply_Chain_Inventory_Analysis.xlsx) · [Read the business summary](Supply_Chain_Inventory_Analysis_Summary.docx)
