#Amozon India Sales Dashboard
** Student:**[JAYA SUHANE] | **Tools Used:**{EXCEL]


## 1. Project overview
The business problem :The business problem is to provide a centralized, easy-to-understand view of Manoj’s business performance, covering sales, profit, products, orders, payments, fulfilment, and geographic performance. The dashboard is designed for Ravi, a non-technical manager,
 to help him monitor key business KPIs, identify trends, and make informed business decisions quickly without needing technical knowledge.

## 2. Dataset
Number of rows:10000 and No of column:13 
date range:01-01-2024 to 30-08-2026

what each section of the brief asked for

No.	Column Name	Brief Description
1	Order_ID		Unique identification number assigned to each customer order.
2	Order_Date	Date on which the customer placed the order.
3	Category		Product category, such as Electronics, Apparel, Beauty, Home & Kitchen, etc.
4	Product		Name or description of the product purchased.
5	Quantity		Number of units purchased in an order.
6	Unit_Price_INR	Price of one unit of the product in Indian Rupees.
7	Discount_Pct	Percentage discount applied to the product or order.
8	Total_Sales_INR	Total sales revenue generated from the order after discount.
9	Profit_INR	Profit earned from the order in Indian Rupees.
10	Payment_Method	Payment method selected by the customer, such as UPI, COD, or Credit/Debit Card.
11	Fulfillment	Method 	used to process and deliver the order, such as Amazon FBA, Seller Flex, or Merchant FBM.
12	Order_Status	Current status of the order, such as Delivered, Shipped, Returned, or Cancelled.
13	Ship_State		Indian state or region where the order is delivered.


## 3. Data preparation
- Checks done: No [missing values, duplicates, data types]
- Fields I created:
14	Month		Month and year extracted from the order date for monthly sales analysis.
15	Date Range	Intended to represent the overall date period covered by the dataset.
- How I treated cancelled and returned orders: [your approach and why]
Treatment of Cancelled and Returned Orders:
I treated cancelled and returned orders separately to maintain accurate sales and profit reporting. Cancelled orders were excluded from completed sales and profit calculations because they did not generate successful transactions. Returned orders were tracked separately to understand return rates and their impact on business performance rather than counting them as successful delivered orders.
Why this approach?
- Cancelled Orders: Excluded to avoid overstating actual sales revenue.
- Returned Orders: Analyzed separately to identify product and customer return patterns.
- Delivered Orders: Used to evaluate successful order fulfilment and completed sales.

## 4. KPI definitions
- Total Sales =
Formula:=SUMIF(N:N,A2,H:H)
Where:
- N:N = Month column in your dataset.
- A2 = Month name in your Pivot Table.
- H:H = Total_Sales_INR column.

- Profit Margin % = 
1. Excel formula

Profit Margin %={Total Profit}/{Total Sales}}*100
If:
- Profit_INR is in column I.
- Total_Sales_INR is in column H.


Excel Formula:
=IFERROR(SUM(I2:I10001)/SUM(H2:H10001)*100,0)

recommendate excel formula:
=IFERROR(SUM(I2:I10001)/SUM(H2:H10001),0)
hen select Home → Percentage (%).
- Return Rate % = 
Return Rate % Formula
Return Rate %=(Total Returned Orders/Total Orders)*100


2. Excel Formula
If:
- Column A = Order ID
- Column B = Return Status (Yes/No)
Use:

##5.  📊 Dashboard Preview

### Sales Overview
![Sales Dashboard](Screenshots/dashboard.png)


## 6. Key findings
Scale: 10,000 unique orders and 24,926 units are recorded in the dataset.
Profitability: total recorded profit is ₹33,167,008.49, with a 21.29% overall margin.
Category concentration: Electronics & Mobiles contributes 79.32% of sales.
Order completion: delivered orders account for 81.47% of all orders.
Cancelled/returned volume: 985 orders, or 9.85%, are marked cancelled or returned.
Payment preference: UPI is the leading payment method by sales.
Geography: Maharashtra is the largest shipping-state market by sales.

## 7. Recommendations
1.Protect profitable growth: Review sales, profit, and margin together by category and product; set margin thresholds for promotions.
2.Reduce avoidable cancellations and returns: Investigate reasons by product, state, fulfillment method, and payment method. Add reason codes if not already captured.
3.Optimize inventory: Prioritize stock availability for the top-selling products and the highest-performing categories, while monitoring slow-moving inventory.
4.Improve monthly planning: Compare month-over-month sales, profit, and orders; annotate campaign periods, holidays, and stockouts to explain peaks and dips.
5.Use regional targeting: Maintain strong service in Maharashtra and Karnataka and evaluate opportunities in other states based on demand and fulfillment cost.
6.Strengthen data quality: Confirm whether cancelled/returned sales should be excluded, reversed, or retained; reconcile the dataset with refunds and accounting records.

## 8. How to use the dashboard
[Which slicers and filters exist and what they do]
Step 1: Understand the KPI cards

Start by checking the main performance indicators:
- Total Sales – Overall revenue generated.
- Total Orders – Number of orders received.
- Total Products – Number of products sold or listed.
- Average Order Value (AOV) – Average revenue per order.
- Total Profit – Overall profit, if available.
- Sales Growth – Compare sales across different periods.

Step 2: Use filters and slicers

Use interactive filters to explore the data:
- Month
- Product Category
- Ship Stae
- Payment Method
-Fulfillment
For example, select Electronics to see how electronics products perform compared with other categories.
2. Business questions your dashboard should answer
Business question			What to analyze
Which category generates maximum sales?	Category-wise sales
Which products are most popular?	Top 10 products
Which state generates the most revenue?	State-wise sales
Which month has the highest sales?	Monthly sales trend
Which payment method is preferred?	Payment analysis
How many orders are cancelled?	Order status
Are customers satisfied?	Product ratings and reviews
These analyses will help you demonstrate business understanding, not just Power BI visualization skills.

3. How to use the dashboard for your portfolio
You can present the project in an interview using this approach:
1. Project objective: Analyze Amazon India's e-commerce sales performance.
2. Tools used: Power BI, Excel, Power Query and DAX (as applicable).
3. Data preparation: Explain how you handled missing values, duplicates and data types.
4. Dashboard: Explain your KPIs, charts, slicers and filters.
5. Insights: Highlight the highest-performing categories, sales trends and customer behavior.
6. Recommendations: Suggest strategies to improve sales and customer satisfaction.
For reference, you can explore this Amazon India Sales Analytics Dashboard project.

## 9. Limitations
The analysis uses the Sheet1 transaction-level table with 10,000 rows and 15 columns.
The report assumes one unique Order_ID represents one order; the dataset contains 10,000 unique Order_ID values.
Profit and sales are reported exactly as supplied in the source columns and have not been reconciled to external accounting records.
Cancelled and returned records have zero recorded profit but non-zero sales; interpretation depends on the source system's accounting logic.
No shipping cost, advertising spend, refund amount, customer identifier, or return reason field was available in the analyzed table, limiting causal analysis.