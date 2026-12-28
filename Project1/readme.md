[README.md](https://github.com/user-attachments/files/36918662/README.md)
# 📊 Superstore Sales and Profit Performance

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-217346)

An interactive two-page Power BI report that shows where a retail superstore makes its sales and where it earns its profit, using the Sample Superstore dataset.

## 🎯 Questions this report answers
- Which product categories sell the most, and which earn the least profit?
- Which regions are the most and least profitable?
- Which individual orders sit behind a given result?

## 🛠️ Skills demonstrated
Data cleaning in Power Query · KPI cards and bar charts · Slicers and page filters · Cross-filtering · Drillthrough navigation

## 📸 Preview
<img width="1162" height="697" alt="Report" src="https://github.com/user-attachments/assets/1e51edfb-ed31-48e0-91cb-c92fbffe212e" />
<img width="1146" height="692" alt="Overview" src="https://github.com/user-attachments/assets/9cbf5c30-7320-4495-8334-b08ca90bbcff" />


### Page 1: Performance overview
- **KPI cards:** total Sales, Profit, Quantity and Discount
- **Total Sales by Product Category:** bar chart
- **Total Profit by Region:** bar chart
- **Slicers:** Region and Category
- **Page filter:** Ship Mode is limited to Standard Class and Second Class
- **Cross-filtering:** selecting a value in one visual filters the others

### Page 2: Order details (drillthrough)
Set up as a drillthrough page on Segment and Profit: right-click a matching data point and choose **Drill through** to see the underlying orders.
- **Order Details Table:** Order ID, Order Date, Customer Name, Region, Category, Sub Category, Quantity, Discount, Sales and Profit
- **Back button** to return to the previous page

## 📈 Headline figures

Page 1 with its Ship Mode filter and no slicer selections:

| Metric | Value |
|---|---|
| Sales | 1,496,803 |
| Profit | 178,567 |
| Quantity | 24,936 |
| Profit margin | 11.9% |

| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | 502,959 | 89,913 | 17.9% |
| Furniture | 502,248 | 11,026 | 2.2% |
| Office Supplies | 491,596 | 77,628 | 15.8% |

| Region | Sales | Profit | Margin |
|---|---|---|---|
| West | 455,550 | 65,703 | 14.4% |
| East | 434,798 | 50,112 | 11.5% |
| South | 257,832 | 37,586 | 14.6% |
| Central | 348,622 | 25,166 | 7.2% |

## 💡 Key insights
- The three categories have similar sales, but Furniture earns far less profit than the other two.
- West has the highest sales and profit.
- Central ranks third in sales but last in profit.

## 🗂️ Data

- **Source:** `Book1.xlsx`, table `Sample___Superstore`
- **Rows after cleaning:** 8,211
- **Order dates:** 3 January 2014 to 30 December 2017

### Data preparation (Power Query)
1. Set column data types, parsing Order Date and Ship Date with the `en-US` locale.
2. Renamed `Sub-Category` to `Sub Category`.
3. Removed rows where Segment is `Home Office`.
4. Split `Order ID` into `Order Region Code` and `Order ID`.
5. Removed the Row ID, Country and Zip Code columns.

### Data model
One fact table, `Sample___Superstore`, with Power BI's automatic date tables linked to Order Date and Ship Date. The report uses column aggregations and has no custom DAX measures.

## 🚀 How to open
1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. Open `Project1_Final.pbix`.
3. To refresh the data, go to **Transform data > Data source settings** and point the source to your copy of `Book1.xlsx`. The saved path is a local drive on the author's computer.

## 📁 Repository structure
```
├── Project1_Final.pbix   # Power BI report
├── README.md             # Project documentation
└── screenshots/          # Report page images
```

## 👤 Author
**Pranjali Pandya** · [GitHub](https://github.com/Pranjali-Pandya)
