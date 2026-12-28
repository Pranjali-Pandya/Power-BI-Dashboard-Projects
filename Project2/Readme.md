[README.md](https://github.com/user-attachments/files/36920698/README.md)
# Myntra Sales Dashboard (Power BI)

A two-page Power BI report on fashion and beauty orders, covering sales performance and product analysis.

> **Note:** This is a portfolio project and is not affiliated with Myntra. The data appears to be sample data (for example, generic product names such as "Product 446"), so the figures do not describe Myntra's actual business.

## Report pages

### 1. Sales Overview
- Total revenue and total orders, each with a month-over-month change and a monthly trend
- Orders by brand and by category
- Orders by city tier
- Filters for brand, category and city tier

### 2. Product Analysis
- Total products and total orders
- Top 10 products by revenue
- Revenue by brand and by city tier
- Orders by status
- Product distribution by category group
- Inventory units by size (XS to XL)

## Dataset

Orders run from **1 January 2023 to 1 May 2025**.

| Source file | Contents |
|---|---|
| `myntra_orders_master.csv` | Orders: product, dates, city, status, quantity, value, discount, payment mode |
| `myntra_product_catalog.csv` | Products: brand, category, base price, season, stock by size |
| `myntra_web_catalog.csv` | Web rating and review count per product |

### Headline figures (unfiltered)

| Metric | Value |
|---|---|
| Orders | 180,000 |
| Net revenue | ₹118.90 Cr |
| Average order value | ₹6,605 |
| Products (SKUs) | 2,500 |
| Brands / categories / cities | 10 / 13 / 8 |

**How to read these:** order and revenue totals include every order status, including cancelled and returned. Each of the four statuses (Delivered, Shipped, Returned, Cancelled) accounts for about a quarter of revenue. Delivered orders alone come to about ₹29.75 Cr.

## Data preparation (Power Query)

- Standardised brand name spelling and capitalisation
- Trimmed extra spaces from category, city tier and order status
- Parsed order dates written in mixed formats
- Calculated delivery days from order and delivery dates
- Joined web ratings and review counts to the product catalog on `SKU`
- Unpivoted the size columns into a separate inventory table
- Grouped smaller categories as "Others" for the distribution chart

## Data model

| Table | Role |
|---|---|
| `Orders` | Fact table, one row per order |
| `Product_Catalog` | Product dimension |
| `Size_Inventory` | Stock per product and size |
| `Date_Table` | Calendar table built in DAX |
| `_Measures` | Holds the DAX measures |

Relationships (many-to-one, single direction):
- `Orders[SKU]` → `Product_Catalog[SKU]`
- `Size_Inventory[SKU]` → `Product_Catalog[SKU]`
- `Orders[Order_Date]` → `Date_Table[Date]`

## Key DAX measures

```DAX
Total Orders      = COUNTROWS(Orders)
Total Revenue     = SUM(Orders[Net_Revenue])
Total Revenue Cr  = DIVIDE([Total Revenue], 10000000)
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
Return Rate %     = DIVIDE(CALCULATE(COUNTROWS(Orders), Orders[Return_Flag] = "Yes"), [Total Orders])
```

The month-over-month measures compare the latest **complete** month with the one before it, so a partial month does not distort the change. The model also has measures for GMV, discount, delivery days and ratings that are not all shown on the report pages.

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Open `Myntra_Dashboard.pbix`. The imported data is stored in the file, so you can explore it without the CSVs.
3. To refresh the data, put the three CSV files in one folder, then go to **Transform data → Edit parameters** and set `DatabasePath` to that folder.

## Author

Pranjali ([@Pranjali-Pandya](https://github.com/Pranjali-Pandya))
