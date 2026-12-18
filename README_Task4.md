# Task 4 – Superstore Sales Dashboard

## Project Overview
This project presents a sales dashboard built in **Microsoft Power BI** using the Sample Superstore dataset. The dashboard is intended to help business stakeholders review sales, profit, quantity, customer segments, shipping methods, and regional performance.

## Dataset
- **File:** `SampleSuperstore.csv`
- **Format:** CSV
- **Records:** 9,994 (standard Sample Superstore dataset)
- **Columns used in the dashboard:** Ship Mode, Segment, Country, City, State, Postal Code, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit.

## Dashboard Components
- KPI cards: Sum of Sales, Sum of Profit, Sum of Quantity, and Sum of Discount.
- Sales by Segment: doughnut chart.
- Profit by Region: bar chart.
- Sales by Ship Mode: pie chart.
- Geographic view: sales/profit by State and Category.
- Additional charts: category and quantity analysis.

## Key Dashboard Figures
The Power BI screenshot shows approximately:
- **Total Sales:** 2.30M
- **Total Profit:** 286.40K
- **Total Quantity:** 38K
- **Total Discount:** 1.56K

Figures are displayed in rounded/abbreviated form as shown in the dashboard.

## Notes and Limitations
- The imported CSV contains 13 fields and does **not** include `Order ID` or `Order Date`.
- Therefore, this version does not provide a true order count or monthly/time-series sales trend.
- The current report page includes a couple of automatically generated charts that can be improved by explicitly assigning meaningful fields (for example, Sales by Category and Sales by Sub-Category).
- Add slicers such as Region, Category, Segment, and Ship Mode to provide interactive filtering.

## Tools
- Microsoft Power BI Desktop
- CSV dataset

## How to Open
1. Open `Task4_Superstore_Dashboard.pbix` in Power BI Desktop.
2. If Power BI asks for the source file, browse to `SampleSuperstore.csv`.
3. Use the report visuals and slicers to explore the data.

## Deliverables
- Power BI dashboard (`.pbix`)
- Dataset (`.csv`)
- This README file
- Task 4 PDF summary/report
- PPT summary (if required by the submission instructions)
