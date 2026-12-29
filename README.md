# Amazon India Sales Dashboard

**Student:** Prathviraj Ahirwar | **Tool used:** Microsoft Excel

## 1. Project overview
This project designs a simple, interactive management dashboard in Microsoft Excel for Manoj to present Amazon India's overall business performance to his manager, Ravi, who comes from a non-technical background. It brings Sales, Profit, Product & Category performance, Customer Order Status, Payment Methods, Fulfillment channels, and Geographic performance into one clear executive view for fast decision-making.

## 2. Dataset
The dataset (`Sales DataSheet`) contains **10,000 rows** and **13 original columns** (`Order_ID`, `Order_Date`, `Category`, `Product`, `Quantity`, `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, `Profit_INR`, `Payment_Method`, `Fulfillment`, `Order_Status`, and `Ship_State`), covering orders from **January 1, 2024 to August 30, 2026** (32 months across 5 categories, 25 products, and 10 Indian states). The project brief requested four core dashboard sections:
1. **Overall Sales & Profit Performance** — Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, Profit Margin %, and Monthly Sales & Profit Trend.
2. **Category & Product Performance** — Category-wise Sales, Profit, Units Sold, and Top 10 Products by Sales.
3. **Order Status & Revenue Loss** — Delivered, Shipped, Returned, and Cancelled Orders, Return Rate %, Cancellation Rate %, and Category-wise Returns & Cancellations.
4. **Payment, Fulfillment & Geographic Performance** — Sales & Profit by Payment Method, Sales & Profit by Fulfillment Method, and State-wise Sales, Profit, and Orders.

## 3. Data preparation
- **Checks done:** Audited all 10,000 rows and confirmed **0 missing values**, **0 duplicate `Order_ID` records** (10,000 unique orders), consistent category/status/state spellings, and valid numeric formatting for Quantity, Unit Price, Discount %, Total Sales, and Profit.
- **Fields I created:** Added an **`Order_Month`** (`YYYY-MM`) helper column in `Sales DataSheet` (14 columns total) to power chronological monthly trend analysis across 2024–2026, along with dynamic KPI formulas (`GETPIVOTDATA`, `IFERROR`) for Average Order Value, Profit Margin %, Return Rate %, and Cancellation Rate %.
- **How I treated cancelled and returned orders:** Cancelled (`500` orders, `₹7.69M` gross sales, `₹0` profit) and Returned (`485` orders, `₹7.96M` gross sales, `₹0` profit) rows were kept in the master dataset rather than removed. Retaining them allows accurate tracking of Return Rate %, Cancellation Rate %, and Category-wise Returns & Cancellations, while users can select `Delivered` in the **Order Status** slicer anytime to inspect completed revenue only.

## 4. KPI definitions
- **Total Sales** = `SUM(Total_Sales_INR)` (₹155.79M / ₹15.58 Crore)
- **Total Profit** = `SUM(Profit_INR)` (₹33.17M / ₹3.32 Crore)
- **Total Orders** = `COUNTA(Order_ID)` (10,000 orders)
- **Total Units Sold** = `SUM(Quantity)` (24,926 units)
- **Average Order Value (AOV)** = `Total Sales / Total Orders` (₹15,579)
- **Profit Margin %** = `(Total Profit / Total Sales) * 100` (21.29%)
- **Return Rate %** = `(Returned Orders / Total Orders) * 100` (4.85%)
- **Cancellation Rate %** = `(Cancelled Orders / Total Orders) * 100` (5.00%)

## 5. Dashboard preview
![Dashboard Overview](screenshots/dashboard-overview.png)

![Categories and Products](screenshots/dashboard-categories.png)

## 6. Key findings
1. **Electronics & Mobiles drives nearly four-fifths of revenue:** *Electronics & Mobiles* generates **₹123.57M (79.32% of total sales)** and **₹26.31M (79.33% of total profit)** from 30.45% of orders, led by *Laptop Backpack* (₹26.53M), *Power Bank 20000mAh* (₹25.55M), *5G Smartphone* (₹24.33M), *Wireless Earbuds* (₹23.85M), and *Smartwatch* (₹23.31M).
2. **UPI and Amazon (FBA) are the dominant business channels:** **UPI** accounts for **₹78.52M (50.40% of total sales, 4,972 orders)**, and **Amazon (FBA)** fulfills **₹107.53M (69.02% of total sales, 7,054 orders)**—outperforming Seller Flex (20.03%) and Merchant FBM (10.95%) combined.
3. **Top three states contribute almost half of total revenue:** **Maharashtra (₹29.55M, 18.97%)**, **Karnataka (₹24.42M, 15.67%)**, and **Delhi (₹22.36M, 14.35%)** together generate **48.99% of total sales** across 4,799 orders.
4. **Returns and cancellations cause significant revenue loss:** **485 returned orders (4.85%)** and **500 cancelled orders (5.00%)** represent **₹15.65M (10.04% of gross sales)** with **₹0 profit**, concentrated highest in *Electronics & Mobiles* (300 lost orders) and *Apparel & Fashion* (258 lost orders).
5. **Consistent monthly performance with a mid-2026 peak:** Monthly revenue ranged from **₹3.89M** (Apr 2025) to a peak of **₹6.44M** (Jul 2026), maintaining a steady **21.29% overall profit margin**.

## 7. Recommendations
1. **Target return and cancellation reduction in Electronics & Apparel:** Implement stricter pre-shipment quality checks for top Electronics SKUs and improved size/product descriptions for Apparel & Fashion to recover part of the **₹15.65M** in gross sales currently lost across 985 returned and cancelled orders.
2. **Double down on Amazon FBA capacity and UPI checkout incentives:** Prioritize stock placement in **Amazon (FBA)** (69.02% of sales) and run instant-discount offers on **UPI** (50.40% of sales) to boost completed deliveries and shift customers away from Cash on Delivery (14.83%).
3. **Diversify revenue beyond Electronics and top-3 metro states:** Cross-sell high-margin *Home & Kitchen* items (11.54% share, 21.35% profit margin) alongside Electronics orders, and expand targeted regional marketing in emerging markets like *Tamil Nadu*, *Uttar Pradesh*, and *Telangana*.

## 8. How to use the dashboard
Open `Amazon Sales Excel Analysis DashBoard.xlsx` in Microsoft Excel and navigate to the **Dashboard** tab. Five interactive slicers sit directly below the KPI bar and dynamically filter all KPI cards and charts:
- **Category** — Filters performance by one or more product categories.
- **Order Status** — Isolates *Delivered*, *Shipped*, *Returned*, or *Cancelled* orders.
- **Payment Method** — Compares *UPI*, *Credit/Debit Card*, *Cash on Delivery (COD)*, *Net Banking*, and *Amazon Pay Later*.
- **Fulfillment** — Filters by *Amazon (FBA)*, *Seller Flex*, or *Merchant (FBM)*.
- **State** — Drills down into any of the 10 Indian states.

To reset any filter back to the full dataset, click the **Clear Filter** icon in the top-right corner of the slicer.

## 9. Limitations
- **No customer-level identifiers:** The dataset does not include `Customer_ID`, so repeat purchase rate, customer lifetime value (CLV), and cohort retention cannot be calculated.
- **No granular cost or return-reason data:** Profit is provided as a single `Profit_INR` column without item-level COGS, shipping fees, ad spend, or specific reasons for returns and cancellations.
- **Partial 2026 coverage:** Data for 2026 ends on **August 30, 2026**, so full-year year-over-year comparisons for 2026 are incomplete until Q4 data is added.
