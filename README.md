# Coffee Shop Sales Analysis | Excel Dashboard

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat&logo=microsoftexcel&logoColor=white) ![Data Analytics](https://img.shields.io/badge/Project-Data%20Analytics-6E473B) ![Dashboard](https://img.shields.io/badge/Dashboard-Interactive-A78D78)

## Project Overview

This project is an interactive Microsoft Excel dashboard developed to analyze coffee shop sales across three store locations in New York City. It transforms transaction-level data into meaningful business insights, focusing on revenue trends, product performance, purchasing patterns and store performance.

The objective is to help business stakeholders monitor key performance indicators and make data-driven decisions related to sales, inventory and staffing.

## Dashboard Preview

![Coffee Shop Sales Dashboard](Dashboard_Preview.png)

## Business Objectives

- Track overall revenue, transaction volume and units sold.
- Identify monthly sales trends and peak transaction hours.
- Compare sales performance across store locations.
- Identify the highest revenue-generating product types and categories.
- Analyze average transaction value across stores.

## Dataset

The dataset contains 149,116 transaction records covering January to June 2023 across three store locations: Astoria, Hell's Kitchen and Lower Manhattan.

The workbook contains 15 data fields, including transaction ID, date, time, quantity, store ID, store location, product ID, unit price, product category, product type and product detail.

Four additional analytical columns are used:

| Column | Purpose |
| --- | --- |
| Revenue | Transaction quantity multiplied by unit price |
| Month | Monthly sales analysis |
| Weekday | Day-of-week transaction analysis |
| Hour | Hourly transaction analysis |

**Dataset Source:** [Trends Product Coffee Shop Sales Revenue Dataset – Kaggle](https://www.kaggle.com/datasets/agungpambudi/trends-product-coffee-shop-sales-revenue-dataset)

## Tools and Techniques

- Microsoft Excel
- Excel Tables and formulas
- PivotTables and PivotCharts
- Conditional formatting for the transaction heatmap
- Interactive slicers for month and product category
- KPI cards and dashboard navigation
- Data preparation, exploratory analysis and data visualization

## Key Performance Indicators

| KPI | Value | Calculation |
| --- | ---: | --- |
| Total Revenue | $698,812.33 | Sum of revenue |
| Total Transactions | 149,116 | Count of transaction IDs |
| Units Sold | 214,470 | Sum of transaction quantities |
| Average Transaction Value | $4.69 | Total revenue / Total transactions |
| Units per Transaction | 1.44 | Units sold / Total transactions |
| Average Selling Price per Unit | $3.26 | Total revenue / Units sold |

*Figures represent the full, unfiltered dataset.*

## Dashboard Features

| Visualization | Analytical purpose |
| --- | --- |
| Monthly Revenue Trend | Track revenue growth and monthly fluctuations |
| Peak Transaction Hours | Identify busy periods using a weekday-by-hour heatmap |
| Revenue by Store | Compare total revenue across the three locations |
| Top 5 Product Types by Revenue | Identify the leading revenue-generating products |
| Revenue Share by Category | Understand the contribution of each product category |
| Average Transaction Value by Store | Compare average spending per transaction across locations |

The dashboard includes interactive month and product category slicers, allowing users to explore sales performance for selected periods and categories.

## Key Insights

- **Revenue growth:** Monthly revenue increased from $81,677.74 in January to $166,485.88 in June, an increase of approximately 103.8%. February recorded the lowest monthly revenue at $76,145.19.
- **Peak transaction hours:** The busiest weekday-hour combination was Tuesday from 10:00 AM to 11:00 AM, with 2,846 transactions. Across all weekdays, the 10 AM hour recorded the highest transaction volume.
- **Store performance:** Hell's Kitchen generated the highest revenue ($236,511.17), followed by Astoria ($232,243.91) and Lower Manhattan ($230,057.25). Revenue was relatively evenly distributed across stores.
- **Product performance:** Barista Espresso was the highest revenue-generating product type ($91,406.20), followed by Brewed Chai tea ($77,081.95).
- **Category performance:** Coffee accounted for 38.63% of total revenue, followed by Tea at 28.11% and Bakery at 11.78%. Together, Coffee and Tea contributed approximately two-thirds of total revenue.
- **Average transaction value:** Lower Manhattan recorded the highest average transaction value ($4.81), despite having the lowest total revenue among the three locations.

## Business Recommendations

- Align staffing and inventory availability with high-demand morning hours, particularly around 10 AM.
- Prioritize inventory planning for popular product types such as Barista Espresso and Brewed Chai tea.
- Test promotional bundles and cross-selling strategies to improve average transaction value and units per transaction.
- Investigate the February revenue decline and monitor whether similar patterns recur with additional historical data.
- Compare store-level sales strategies to identify opportunities to improve transaction value and overall revenue.

## Project Structure

```text
Coffee-Shop-Sales-Analysis/
├── Coffee_Shop_Sales_Dashboard.xlsx
├── Dashboard_Preview.png
└── README.md
```

The Excel workbook contains three worksheets:

| Worksheet | Description |
| --- | --- |
| Dashboard | Interactive dashboard with KPI cards, visuals and slicers |
| Analysis | Supporting PivotTables and KPI calculations |
| coffee-shop-sales-revenue | Transaction-level dataset and derived columns |

## How to Use

1. Download the [Excel workbook](Coffee_Shop_Sales_Dashboard.xlsx) from this repository.
2. Open the file in Microsoft Excel desktop.
3. Navigate to the Dashboard worksheet.
4. Use the month and product category slicers to explore the data.
5. Clear slicer selections to return to the overall sales view.
6. Explore the Analysis and data worksheets for the underlying calculations and transaction records.

For the best experience, use the desktop version of Microsoft Excel, as GitHub does not provide full interactive Excel dashboard functionality.

## Conclusion

This project demonstrates how Microsoft Excel can be used to transform raw transactional data into an interactive business intelligence dashboard. It showcases practical skills in data preparation, sales analysis, KPI development, PivotTables, data visualization and business insight generation.

## Author

**Abhiram K R**

[LinkedIn](https://www.linkedin.com/in/abhiram-k-r-3336392b4/) | [GitHub](https://github.com/abh1ramkr)
