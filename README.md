# Amazon India Sales Dashboard
**Student:** Janani K | **Tool used:** Microsoft Excel

## 1. Project overview
Manoj needs a simple dashboard to show his manager Ravi, who is not from a technical background, how the Amazon India business is performing. It covers sales, profit, products, order status, payment, fulfilment and states on one page.

## 2. Dataset
10,000 orders and 13 columns, dated 1 January 2024 to 30 August 2026: order ID and date, category, product, quantity, unit price, discount, total sales, profit, payment method, fulfilment, order status and ship state. It has 5 categories, 25 products and 10 states.

## 3. Data preparation
- Checks done: no missing values, no duplicate rows or order IDs. Total sales matches Quantity × Unit Price × (1 − Discount) within rounding. Order dates are stored as text (YYYY-MM-DD).
- Fields created (in a hidden `Data` sheet inside the dashboard file): Year, Month, Net Sales, Net Units and a filter flag (Selected).
- Cancelled and returned orders: they are included in Total Sales and Total Orders, but excluded from Net Sales and Units Sold. Their profit is already zero in the data. All sales charts use Net Sales.
- The original file in `data/` is unchanged.

## 4. KPI definitions
| KPI | Formula |
|---|---|
| Total Sales | Sum of Total_Sales_INR, all orders |
| Net Sales | Sum of Total_Sales_INR for Delivered and Shipped orders |
| Total Profit | Sum of Profit_INR |
| Total Orders | Count of orders |
| Units Sold | Sum of Quantity for Delivered and Shipped orders |
| Average Order Value | Net Sales ÷ (Delivered + Shipped orders) |
| Profit Margin % | Total Profit ÷ Net Sales |
| Return Rate % | Returned orders ÷ Total Orders |
| Cancellation Rate % | Cancelled orders ÷ Total Orders |
| Sales Lost | Total Sales − Net Sales |

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Net sales are ₹14.01 Cr and profit is ₹3.32 Cr, a margin of 23.67%.
2. Comparing January to August of each year, net sales were ₹3.49 Cr in 2024, ₹3.45 Cr in 2025 and ₹3.73 Cr in 2026. Sales were flat in 2025 and grew about 8% in 2026.
3. Electronics & Mobiles gives 79% of net sales. Its top five products (Laptop Backpack, Power Bank, 5G Smartphone, Wireless Earbuds, Smartwatch) alone give about 79%. Margins are similar in every category (about 23 to 24%).
4. 4.85% of orders were returned and 5.00% cancelled, losing ₹1.56 Cr (about 10% of total sales). Electronics accounts for ₹1.24 Cr of this loss.
5. Maharashtra, Karnataka and Delhi give 49% of net sales. UPI gives 50% of net sales, and Amazon (FBA) fulfils 69%.

## 7. Recommendations
1. Reduce losses in Electronics first: check the reasons for returns and cancellations, and improve product descriptions and pre-dispatch quality checks. This category holds most of the lost value.
2. Lower the dependence on Electronics by promoting Home & Kitchen and Apparel, which earn a similar margin.
3. Keep stock and delivery strong in the top three states, and test targeted offers in Rajasthan and Kerala, which have the fewest orders.

## 8. How to use the dashboard
Open `dashboard/Amazon_India_Dashboard.xlsx` in Excel. Use the yellow drop-down boxes at the top (Year, Category, State, Payment, Fulfilment). All cards and charts update. Choose "All" to reset.

## 9. Limitations
- Data ends on 30 August 2026, so compare 2026 with the same months of earlier years.
- The data has no reasons for returns or cancellations, and no customer details.
- Filtering uses drop-down boxes, not Excel slicers.
