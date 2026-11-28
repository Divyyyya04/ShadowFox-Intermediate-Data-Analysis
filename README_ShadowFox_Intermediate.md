# Customer Behaviour & Revenue Performance Analysis

## Project Overview
This intermediate-level Data Analyst project explores customer purchase behaviour and revenue performance using a fictional e-commerce dataset. The analysis was prepared in Microsoft Excel and focuses on repeat purchasing, customer segments, product categories, regions, sales channels, and monthly trends.

## Dataset
- 1,506 raw transaction rows
- 1,500 unique orders after removing duplicate Order_ID records
- 475 unique customers
- Date range: January 2024 to December 2025
- Currency: Indian Rupees (INR)

**Important:** The dataset is synthetic and was created for learning and internship practice. It does not represent a real company or real customer transactions.

## Data Preparation
- Removed 6 duplicate rows using `Order_ID` as the order key.
- Standardized text fields by trimming extra spaces and normalizing category capitalization.
- Replaced missing `Region` and `Payment_Method` values with `Unknown` rather than guessing.
- Prepared date and numeric fields for analysis.
- Added month, year, month-name, profit-margin, and order-value helper fields.

## Analysis Areas
- Customer-level order frequency and one-time/repeat customer classification
- Revenue and profit contribution
- Monthly revenue and profit trends
- Product category and individual product performance
- Regional, customer-segment, and sales-channel comparisons
- Cohort-based customer activity view

## Key Metrics
- Total revenue: ₹4,457,192.67
- Total profit: ₹1,746,842.67
- Total orders: 1,500
- Unique customers: 475
- Repeat customer rate: 81.5%
- Average order value: ₹2,971.46
- Overall profit margin: approximately 39.2%

## Workbook Contents
The Excel workbook includes:
- `Dashboard`
- `Raw_Data_Original`
- `Cleaned_Data`
- `Customer_Analysis`
- `Monthly_Trends`
- `Category_Analysis`
- `Regional_Analysis`
- `Segment_Analysis`
- `Channel_Analysis`
- `Product_Analysis`
- `Cohort_Activity`
- `Business_Insights`
- `Cleaning_Log`
- `KPI_Definitions`

## Business Recommendations
1. Test targeted re-engagement campaigns for one-time customers and measure whether repeat purchases increase.
2. Maintain good service for high-value repeat customers while broadening the customer base.
3. Review inventory and promotion effectiveness across product categories.
4. Compare regions and channels using profit, margin, customer count, and acquisition costs before reallocating budgets.
5. Use observed monthly patterns to support inventory and campaign planning, while checking for promotions, holidays, and stock availability before attributing causes.

## Tools
- Microsoft Excel
- Spreadsheet data cleaning, summary analysis, and charts

## Limitations
This is a synthetic practice dataset. Findings are descriptive and cannot establish the causes of customer behaviour. The workbook's summary tables are pre-calculated; they are not interactive PivotTables or live formula-driven reports.

## Author
Divya Singh
