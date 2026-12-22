Task 6 - Sales Trend Analysis

Objective
Analyze monthly revenue and order volume using SQL aggregation.

Dataset
Table: online_sales
Columns: order_id, order_date, amount, product_id

 Approach
- Used EXTRACT / strftime to get year and month from order_date
- Used SUM(amount) for total_revenue
- Used COUNT(DISTINCT order_id) for order_volume
- Grouped by year and month
- Sorted by year and month

 Results
- 2024-01: Revenue 2500000, Orders 2
- 2024-02: Revenue 650000, Orders 2

 Insight
January had higher revenue than February, even though both months had 2 orders.