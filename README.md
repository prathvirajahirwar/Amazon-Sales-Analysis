# Amazon India Sales Dashboard

**Student** Prathviraj Ahirwar · **Tool** Microsoft Excel

## 1. Project overview

I built this interactive Excel dashboard to help Manoj present Amazon India's business performance to Ravi, his non-technical manager.

Ravi can review sales and profit at a glance, then explore products, categories, order status, payment methods, fulfillment channels and geographic performance.

## 2. Dataset

The `Sales DataSheet` worksheet contains **10,000 orders** from **January 1, 2024 to August 30, 2026**. It covers 32 months, 5 categories, 25 products and 10 Indian states.

| Data group | Original columns (13) |
| --- | --- |
| Orders | `Order_ID`, `Order_Date`, `Order_Status` |
| Products | `Category`, `Product`, `Quantity` |
| Pricing and profit | `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, `Profit_INR` |
| Payment and delivery | `Payment_Method`, `Fulfillment`, `Ship_State` |

### Dashboard requirements

| Section | Metrics and comparisons |
| --- | --- |
| Sales and profit | Total sales, profit, orders, units sold, average order value, profit margin and monthly sales and profit trends |
| Categories and products | Sales, profit and units sold by category, plus the top 10 products by sales |
| Order status and revenue loss | Delivered, shipped, returned and cancelled orders, return and cancellation rates, and returns and cancellations by category |
| Payments, fulfillment and geography | Sales and profit by payment and fulfillment method, plus sales, profit and orders by state |

## 3. Data preparation

- **Data quality.** I audited all 10,000 rows and found no missing values or duplicate order IDs. All 10,000 IDs were unique.
- **Consistency.** I checked category, order status and state spellings, along with numeric formats for quantity, unit price, discount percentage, sales and profit.
- **Monthly trends.** I added `Order_Month` in `YYYY-MM` format as the 14th column in `Sales DataSheet` to sort months chronologically across 2024–2026.
- **Dynamic KPIs.** I used `GETPIVOTDATA` and `IFERROR` to update average order value, profit margin, return rate and cancellation rate as filters change.

### Returned and cancelled orders

| Status | Orders | Gross sales | Profit |
| --- | ---: | ---: | ---: |
| Returned | 485 | ₹7.96M | ₹0 |
| Cancelled | 500 | ₹7.69M | ₹0 |
| **Total** | **985** | **₹15.65M** | **₹0** |

I kept these orders in the dataset to calculate both rates and compare returns and cancellations across categories.

> **Reading the totals** — Unfiltered sales include all order statuses. Select **Delivered** in the **Order Status** slicer to see revenue from completed deliveries only.

## 4. KPI definitions

| KPI | Calculation | All orders |
| --- | --- | ---: |
| Total sales | `SUM(Total_Sales_INR)` | ₹155.79M (₹15.58 crore) |
| Total profit | `SUM(Profit_INR)` | ₹33.17M (₹3.32 crore) |
| Total orders | `COUNTA(Order_ID)` | 10,000 |
| Total units sold | `SUM(Quantity)` | 24,926 |
| Average order value (AOV) | `Total sales / Total orders` | ₹15,579 |
| Profit margin | `(Total profit / Total sales) × 100` | 21.29% |
| Return rate | `(Returned orders / Total orders) × 100` | 4.85% |
| Cancellation rate | `(Cancelled orders / Total orders) × 100` | 5.00% |

## 5. Dashboard preview

![Dashboard overview](screenshots/dashboard-overview.png)

![Category and product performance](screenshots/dashboard-categories.png)

## 6. Key findings

### Electronics & Mobiles generated nearly four-fifths of sales

The category accounted for **30.45% of orders**, **₹123.57M in sales (79.32%)** and **₹26.31M in profit (79.33%)**.

| Leading product | Sales |
| --- | ---: |
| Laptop Backpack | ₹26.53M |
| Power Bank 20000mAh | ₹25.55M |
| 5G Smartphone | ₹24.33M |
| Wireless Earbuds | ₹23.85M |
| Smartwatch | ₹23.31M |

### UPI and Amazon FBA led their channels

- **UPI** accounted for ₹78.52M in sales (50.40%) across 4,972 orders.
- **Amazon (FBA)** handled 7,054 orders worth ₹107.53M. Its 69.02% sales share exceeded Seller Flex (20.03%) and Merchant FBM (10.95%) combined.

### Three regions generated nearly half of sales

| Region | Sales | Share of sales |
| --- | ---: | ---: |
| Maharashtra | ₹29.55M | 18.97% |
| Karnataka | ₹24.42M | 15.67% |
| Delhi | ₹22.36M | 14.35% |

Together, these regions accounted for **48.99% of sales** across **4,799 orders**.

### Returns and cancellations affected 10.04% of gross sales

The 485 returns (4.85%) and 500 cancellations (5.00%) represented **₹15.65M in gross sales** and generated **₹0 profit**.

Electronics & Mobiles had the most affected orders (300), followed by Apparel & Fashion (258).

### Monthly sales peaked in July 2026

Monthly sales were relatively consistent, ranging from **₹3.89M in April 2025** to **₹6.44M in July 2026**. The overall profit margin was **21.29%**.

## 7. Recommendations

### Reduce returns and cancellations

Strengthen pre-shipment quality checks for leading electronics SKUs and improve sizing guides and product descriptions for apparel. These changes could help recover part of the ₹15.65M tied to 985 affected orders.

### Expand FBA capacity and encourage UPI payments

Prioritize inventory placement through Amazon FBA (69.02% of sales) to support more completed deliveries. Test instant UPI discounts to increase UPI's share (50.40%) and reduce reliance on Cash on Delivery (14.83%).

### Diversify beyond electronics and the three largest markets

- Cross-sell Home & Kitchen items with electronics. The category contributed 11.54% of sales and earned a 21.35% profit margin.
- Expand targeted regional marketing in Tamil Nadu, Uttar Pradesh and Telangana.

## 8. How to use the dashboard

Open `Amazon Sales Excel Analysis DashBoard.xlsx` in Microsoft Excel and select the **Dashboard** tab. The five slicers below the KPI bar update all KPI cards and charts.

| Slicer | Available filters |
| --- | --- |
| Category | One or more product categories |
| Order Status | Delivered, Shipped, Returned or Cancelled |
| Payment Method | UPI, Credit/Debit Card, Cash on Delivery (COD), Net Banking or Amazon Pay Later |
| Fulfillment | Amazon (FBA), Seller Flex or Merchant (FBM) |
| State | Any of the 10 Indian states |

To reset a slicer, click **Clear Filter** in its top-right corner. Clear all active slicers to restore the full dataset.

## 9. Limitations

- **Customer history.** Without `Customer_ID`, the dashboard cannot measure repeat purchase rate, customer lifetime value (CLV) or cohort retention.
- **Costs and return reasons.** The dataset provides only `Profit_INR`, with no breakdown of item-level cost of goods sold (COGS), shipping fees or ad spend. It also omits reasons for returns and cancellations.
- **Partial 2026 coverage.** Data ends on August 30, 2026. Full-year comparisons with previous years require the remaining 2026 records, including Q4.
