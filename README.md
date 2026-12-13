# Customer Shopping Behaviour Analysis: RFM Segmentation (Python + Tableau)

## Business Question
**Who are the most valuable customers, and what drives repeat purchases?**

![dashboard overview](dashboard_overview.png)

## Key Findings
- **1,468 customers, 26,631 orders, 4.36M in sales** (2019), about 2,970 per customer. Sales are after coupon discounts and before tax and delivery.
- **Half of the customers (734 of 1,468) bought on only one day all year.** Repeat buying is the weak point of this shop.
- **A small group carries a large part of sales.** Champions are 10.6% of customers (156) but bring **28.8% of sales** (average 8,053 per customer, 6.2 shopping days). Champions plus Loyal are 20.5% of customers and bring 45.4% of sales.
- **The two biggest groups are one-time shoppers.** *Promising* (24% of customers) bought recently but on only 1.4 days on average, so the task is a second visit. *Lost* (35% of customers) last bought about 258 days before year end, but brought 852K in past sales, so a win-back test is worth trying.
- **Three Nest categories bring about 68% of sales** (Nest-USA 55%, Nest 11%, Nest-Canada 2%). Office sells the most items (about 88K) but only 6% of sales.
- **Sales peak in November and December** (about 473K each, roughly 30% above the monthly average). February, May and June are the lowest (about 290K).
- **Chicago and California bring 66% of sales.** Chicago customers spend the most (3,322 each), New Jersey the least (2,563).
- **Tenure, gender and coupon use did not explain repeat shopping.** Average shopping days are 2.1 to 2.4 across tenure groups and 2.2 for both genders. Orders with a coupon contain more items (12.9 vs 5.3) but have similar sales (167 vs 160), so this analysis cannot say that coupons cause bigger baskets.

## Recommendations (to test, not to assume)
- **Promising customers:** test an offer for a second visit shortly after the first.
- **Lost customers:** test a win-back campaign, since they spent 852K before.
- **Champions:** protect this group first (29% of sales from 11% of customers).
- Prepare stock and campaigns for the November to December peak.

## Dataset
- **Source:** [Online Shopping Dataset](https://www.kaggle.com/datasets/jacksondivakarr/online-shopping-dataset) by Jackson Divakar R on Kaggle
- **License:** Apache 2.0
- **Content:** 52,955 product-line rows, 21 columns, 1 January to 31 December 2019. Customers are in the USA (Chicago, California, New York, New Jersey, Washington DC).
- **Important:** the source does not say whether the data is real or synthetic.

## Tools
Python (pandas, NumPy) in Google Colab for cleaning and RFM, Tableau Public for the dashboard.

## Method
1. **Loaded and checked** the data: shape, types, missing values, ranges.
2. **Cleaned:** dropped 31 empty rows, the row-number column and the duplicate `Date` column.
3. **Excluded `Offline_Spend` and `Online_Spend`.** They have only one value per date, so they are company-level daily numbers and not customer spending.
4. **Defined an order as `CustomerID` + `Transaction_ID`.** Transaction IDs are reused by different customers: there are 25,061 IDs but 26,631 real orders.
5. **Built sales per product line** as quantity × price × (1 − discount), where the discount counts only when the coupon status is "Used". Tax and delivery are not included. Large quantities (up to 900, mostly cheap items) were kept.
6. **Found that one shopping trip is split into several order IDs** (about 8.3 orders per shopping day). So **Frequency is the number of shopping days**, not the number of orders. Counting orders would have made some customers look far more loyal than they are.
7. **RFM scores:** Recency = days from the last order to 1 Jan 2020, Frequency = shopping days (scores 1, 2, 3, 4–6, 7+), Monetary = total sales. Recency and Monetary are scored in 5 equal groups, so very large buyers cannot dominate.
8. **Segments** from the scores: Champions (R ≥ 4, F ≥ 4), Loyal (R ≥ 3, F ≥ 3), Promising (R ≥ 4, F ≤ 2), At risk (R ≤ 2, F ≥ 3), Lost (R ≤ 2, F ≤ 2), and Needs attention for the rest.
9. **Compared segments** by tenure, gender, coupon use and order value, and looked at categories, months and locations.
10. **Built the Tableau dashboard** and checked its numbers against the notebook.

## Assumptions and Limitations
- **One year of data only.** "Lost" and "At risk" mean no order for many months before 31 December 2019, not that the customer left for good. The data starts on 1 January 2019, so the "first category" a customer bought is the first in 2019, not the first ever.
- **Segment rules are my own choice.** Other cut-offs would move some customers between segments.
- **Missing coupon codes** (400 rows in four categories) were treated as "no coupon".
- **The category chart shows all customers.** It comes from a separate file and does not react to the filters.
- The monthly chart axis does not start at zero.
- The analysis shows what goes **with** customer value, not what **causes** it.

## Files
- `customer_shopping_behaviour.ipynb`: full analysis notebook
- `customer_segments.csv`: one row per customer, with RFM scores and segment
- `orders.csv`: one row per order
- `category_sales.csv`: sales per product category
- `customer_behavior_dashboard.twbx`: Tableau workbook
- `dashboard_overview.png`: dashboard image

## Author
P S Nivedya | [LinkedIn](https://linkedin.com/in/p-s-nivedya-703236354)
