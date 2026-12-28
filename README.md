# Amazon India Sales Dashboard

**Microsoft Excel · Sapphire IQ internship project · Prathviraj Ahirwar**

I built this Excel dashboard to explore 10,000 orders placed between 1 January 2024 and 30 August 2026. It brings sales, profit, order status, and fulfillment data into one view so a manager can compare categories, products, and states without working through individual orders.

[Open the Excel workbook](./Amazon%20India%20Dashboard%20Final.xlsx)

## Key results

With all five filters cleared, the dashboard shows the following figures.

| Metric | Result |
| --- | ---: |
| Recorded sales | ₹155,789,893.89 |
| Profit | ₹33,167,008.49 |
| Orders | 10,000 |
| Units sold | 24,926 |
| Average order value | ₹15,578.99 |
| Profit margin | 21.29% |

## What stood out

- **Electronics & Mobiles accounted for 79.32% of sales** from 3,045 orders. That means roughly three in ten orders generated nearly four-fifths of recorded sales.
- **Laptop Backpack** ranked first among products, with ₹26,529,187.41 in sales. The top 10 products together accounted for 90.85% of sales.
- **Maharashtra** led the 10 states in the dataset with 1,840 orders, ₹29,554,237.21 in sales, and ₹6,301,731.56 in profit.
- **UPI** generated the most sales among payment methods at ₹78,515,436.26. Amazon (FBA) led fulfillment methods by sales, while Seller Flex had the highest profit margin at 21.84%.
- **985 orders were returned or cancelled.** The dataset records 485 returns and 500 cancellations, giving rates of 4.85% and 5.00% respectively.

## Try the dashboard

1. Download the workbook and open it in the Microsoft Excel desktop app.
2. On **Dashboard**, use the **Category**, **Order Status**, **Payment Method**, **Fulfillment**, and **State** slicers to narrow the results.
3. Select **Electronics & Mobiles** under Category. With the other filters cleared, the order count should change from 10,000 to **3,045**. Open **OBJ 2.4** to see which products led sales in that category.
4. Use the clear-filter icon on each active slicer to restore the full dataset.

## Workbook guide

| Worksheet | What to explore |
| --- | --- |
| Dashboard | Six headline metrics, five slicers, and 11 charts |
| OBJ 1.1 | Monthly sales, profit, and profit margins |
| OBJ 2.1 | Category sales, rankings, and share of total sales |
| OBJ 2.2 | Category profit, rankings, and share of total profit |
| OBJ 2.3 | Units sold and each category’s share of volume |
| OBJ 2.4 | Top 10 products by sales and their contribution to total sales |
| OBJ 3.1 | Delivered, shipped, returned, and cancelled orders, plus returns and cancellations by category |
| OBJ 4.1 | Sales and profit by payment method, fulfillment method, and state, plus state-level order counts |
| Sales DataSheet | Order-level data used by the PivotTables |

## How the calculations work

The workbook uses Excel PivotTables, slicers, and formula-linked charts. A shared PivotTable cache lets the reports use the same order data. Formulas such as `SUMIF`, `RANK`, and `INDEX` with `MATCH` summarize the filtered results and rank products.

| Metric | Calculation |
| --- | --- |
| Average order value | Recorded sales ÷ order count |
| Profit margin | Profit ÷ recorded sales |
| Return rate | Returned orders ÷ selected orders |
| Cancellation rate | Cancelled orders ÷ selected orders |

## Reading the figures

Recorded sales include all selected order statuses, including returned and cancelled orders. The workbook shows their order values separately because the dataset does not establish actual refund costs or final financial losses.

For a return or cancellation rate across all statuses, clear **Order Status** first. The other four slicers can stay active. August 2026 includes data only through 30 August, so it is a partial month.
