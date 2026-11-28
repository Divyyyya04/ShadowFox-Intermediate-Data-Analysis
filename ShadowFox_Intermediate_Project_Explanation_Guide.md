# ShadowFox Intermediate Project – Explanation Guide

## Project purpose
This project studies customer purchase behaviour and revenue performance for a fictional e-commerce business using Microsoft Excel. It explores repeat purchasing, customer segments, products, regions, sales channels and monthly trends.

## Dataset and honesty note
The dataset is synthetic (created for practice), not real company/customer data. It contains 1,506 raw rows, 1,500 unique orders and 475 distinct customer IDs before cleaning. One row represents one order.

## Data cleaning performed
- Removed 6 duplicate rows using Order_ID as the unique order key; kept the first occurrence.
- Standardized text by trimming extra spaces and converting category names to title case.
- Filled 8 missing Region entries and 4 missing Payment_Method entries as "Unknown". No values were guessed.
- Prepared order dates and numeric fields for analysis.
- Added Month, Year, Month_Name, Profit_Margin and Order_Value helper fields.
- Final cleaned dataset has 1,500 unique orders.

## Main metrics and definitions
- Total Revenue = sum of Revenue (net of discounts): ₹4,457,192.67
- Total Profit = sum of Profit: ₹1,746,842.67
- Total Orders = distinct Order_ID count: 1,500
- Unique Customers = distinct Customer_ID count: 475
- Repeat Customers = customers with at least 2 distinct orders: 387
- Repeat Customer Rate = Repeat Customers / Unique Customers: 81.5%
- One-time Customers = customers with exactly 1 order: 88
- Average Order Value = Total Revenue / Total Orders: ₹2,971.46
- Profit Margin = Total Profit / Total Revenue: 39.2%
- Repeat Customer Revenue Share = revenue from repeat customers / total revenue: 94.0%
- Top 10% Customer Revenue Share = revenue from the top 10% customers by revenue / total revenue: 25.8%

## Key findings from this dataset
- Repeat customers: 387 of 475 customers (81.5%) purchased more than once.
- Repeat customers generated ₹4,189,009.55, or 94.0% of total revenue.
- Top 10% of customers by revenue account for 25.8% of total revenue.
- Highest revenue category: Electronics (₹1,482,498.62); lowest: Beauty (₹681,418.04).
- Highest revenue customer segment: Consumer (₹2,752,622.37).
- Highest revenue region: East (₹1,195,239.50).
- Highest revenue channel: Website (₹1,575,880.09).
- Highest revenue month: 2024-12 (₹255,120.50); lowest: 2024-09 (₹116,226.96).

## Workbook sheet guide
- Dashboard: KPI cards and charts for monthly revenue, category revenue, segment revenue and channel revenue share.
- Raw_Data_Original: unchanged source rows for audit/reference.
- Cleaned_Data: prepared transaction-level dataset used for analysis.
- Customer_Analysis: one row per customer with order count, revenue, profit, first/last purchase and one-time/repeat label.
- Monthly_Trends: monthly orders, customers, revenue, profit and month-over-month revenue change.
- Category_Analysis: revenue, profit, order and customer metrics by category.
- Regional_Analysis: region-level performance.
- Segment_Analysis: customer segment performance, revenue per customer and margin.
- Channel_Analysis: sales channel performance.
- Product_Analysis: product-level revenue, units, profit and margin.
- Cohort_Activity: active customers by first-purchase cohort and months since first purchase. This is a simple activity view, not a formal causal retention study.
- Business_Insights: evidence-based interpretations and recommendations.
- Cleaning_Log: cleaning actions and counts.
- KPI_Definitions: metric values, formulas/definitions and units.

## Recommendations and limitations
1. Test customer re-engagement campaigns for one-time buyers and measure incremental repeat purchases.
2. Maintain service quality for high-value repeat customers while broadening the customer base.
3. Review stock and promotion effectiveness in high-revenue categories; investigate low-performing categories.
4. Compare regions and channels using profit, margin, customer count and marketing costs before reallocating budget.
5. Plan inventory and campaigns around observed monthly peaks, but check promotions, holidays and stockouts before assigning causes.

Because this is synthetic practice data, these results are examples for learning and cannot be presented as findings about a real company. Revenue patterns show association, not proof of why customers behave in a particular way. The workbook's summary tables are pre-calculated; they are not interactive PivotTables or live formula-driven reports.
