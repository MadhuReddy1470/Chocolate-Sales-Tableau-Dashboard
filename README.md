# Chocolate Sales Performance Dashboard

## Project Overview
This project uses Tableau to analyze chocolate sales performance across product categories, brands, countries and time periods. The interactive dashboard helps users monitor key business metrics and explore sales patterns.

## Tools Used
- Tableau Public (Desktop Edition)
- Microsoft Excel for data quality validation
- CSV datasets

## Dataset Description
| File | Description |
| --- | --- |
| sales.csv | Sales transactions, revenue, profit, quantity and order details |
| products.csv | Product IDs, names, categories and brands |
| stores.csv | Store IDs, countries, cities and store details |
| customers.csv | Customer IDs and customer attributes |
| calendar.csv | Dates and calendar attributes |

## Data Preparation
- Connected all five CSV files in Tableau using logical relationships.
- Related sales to products, stores and customers using their respective IDs.
- Related sales Order Date to the calendar Date field.
- Investigated missing product categories and checked unmatched product IDs in Excel.
- Retained affected sales rather than excluding them, using calculated fields to display Unknown Category and Unknown Brand.

```tableau
IFNULL([Category], "Unknown Category")
IFNULL([Brand], "Unknown Brand")
```

## Key Performance Indicators
| KPI | Calculation |
| --- | --- |
| Total Revenue | SUM([Revenue]) |
| Total Profit | SUM([Profit]) |
| Total Quantity | SUM([Quantity]) |
| Total Orders | COUNTD([Order Id]) |
| Profit Margin | SUM([Profit]) / SUM([Revenue]) |

## Dashboard Visualizations
- Monthly Revenue Trend: line chart showing revenue over time.
- Revenue by Category: descending horizontal bar chart.
- Revenue by Country: filled geographical map colored by revenue.
- Revenue by Brand: descending horizontal bar chart.
- Interactive chart filters enable exploration of selected segments.

## Key Findings
- Total revenue is approximately 25.49 million.
- Overall profit margin is approximately 40%.
- Praline is the highest revenue-generating product category in the unfiltered category chart.
- Approximately 247,481 in revenue is associated with unknown product categories, representing about 0.97% of total revenue.
- Product IDs P0000 and P0201 were investigated as unmatched IDs. Retaining unknown categories prevents their revenue from being lost in the analysis.

## Dashboard Preview
![Chocolate Sales Performance Dashboard](Output%20screenshots/Chocolate_Sales_Dashboard.png)

## Project Files
- `Chocolate_Sales_Dashboard.twbx` — Tableau packaged workbook.
- `Chocolate_Sales_Dashboard.png` — exported dashboard image in the Output screenshots folder.
- `README.md` — project documentation.
- Source CSV datasets.

## How to Use
1. Open the packaged workbook in Tableau Desktop or Tableau Public Desktop Edition.
2. Navigate to the Chocolate Sales Dashboard tab.
3. Select a category, country or brand to explore the corresponding sales metrics where chart filtering is enabled.
4. Clear the selection to restore the overall dashboard view.

## Skills Demonstrated
Data preparation, data modeling, data quality validation, calculated fields, KPI development, data visualization, interactive dashboard design and business analysis.

## Conclusion
The dashboard provides a consolidated view of chocolate sales performance and supports data-driven exploration of revenue, profitability and sales trends while preserving records with missing product information.
