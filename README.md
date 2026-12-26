# Amazon E-commerce Sales Analysis (Power BI)

![Dashboard](dashboard.png)

By **Arijit Majumder** — fresher Data Analyst (MBA in Data Analytics, EIILM Kolkata). Learning portfolio project, built the way I would build a first sales dashboard for a marketplace category team.

**Business problem:** Sales look healthy at ₹7.05 crore, but is the business actually making money on every order — or is discounting quietly eating the profit?

**Tools:** Power BI (dashboard + DAX), Excel for spot-checks, CSV as the data layer.

## Key insights at a glance

| Metric | Value | What it means for the business |
|---|---|---|
| Total sales | ₹7.05 crore (12,000 orders) | A solid order base, not a toy sample |
| Average order value | ₹5,875 | Basket size is driven by Electronics, not small items |
| Total profit / margin | ₹0.92 crore / 13.1% | Overall margin is fine — the problem is concentrated |
| Electronics share | ₹3.57 crore = 50.6% of sales | Half the business rides on one category |
| Orders with 30%+ discount | 2,188 = 18.2% | Nearly 1 in 5 orders is deeply discounted |
| Margin on 30%+ discount orders | **−3.9%** | These orders lose money after discount |
| Margin below 30% discount | +15.9% | Normal discounting is profitable; the cliff is at 30% |
| Return rate | 7.0% (841 orders) | Returns are a steady cost line worth tracking |
| Average rating | 4.08 / 5 | Customers are broadly happy; this is a margin problem, not quality |
| Best month | June, ₹0.64 crore | Monthly sales are flat (₹0.54–0.64 crore), no seasonal spike to hide behind |

## Detailed findings

1. **Deep discounting flips margin negative.** Every band below 30% earns ~15.9% margin (0–10%, 10–20%, 20–30% all sit there). At 30%+ margin drops to −3.9%. That is a cliff, not a slide. Recommendation: cap blanket discounts around 25–30% and replace deeper cuts with targeted coupons (first order, category-specific, cart-value based) so the discount buys a behaviour instead of giving away margin.
2. **Electronics is half the business.** ₹3.57 crore of ₹7.05 crore (50.6%, 3,644 orders). Fashion is second at 17.1% (₹1.21 crore), Home & Kitchen 12.8%, Beauty 7.6%, Sports 6.4%, Books 5.5%. Recommendation: protect Electronics availability and pricing first, but grow Fashion/Home so one category does not decide the quarter.
3. **Category margins are all ~13%, so the lever is discount policy, not mix.** Beauty 13.3%, Home & Kitchen 13.2%, Fashion 13.1%, Electronics 13.0%, Sports 13.0%, Books 12.7%. No category is structurally broken, so fixing the discount cliff helps everywhere at once.
4. **South and North drive revenue.** South ₹2.01 crore (28.5%) + North ₹1.99 crore (28.2%) = 56.7% of sales. West 19.6%, East 15.6%, Central 8.2%. Recommendation: delivery-promise and warehouse investment should follow South/North first; Central is the open question — low demand or low reach?
5. **Returns are 7.0% and deeper discounts do not reduce them.** Return rate by discount band: 7.2% (0–10%), 6.2% (10–20%), 7.9% (20–30%), 7.4% (30%+). Deep discounts do not even buy fewer returns. Recommendation: attack returns with size/fit information and product content, not price cuts.
6. **Ratings are healthy and flat (4.06–4.10 by category, 4.08 overall).** No category customers hate — again pointing at pricing policy, not product quality.
7. **No strong seasonality.** Months range ₹0.54 crore (November) to ₹0.64 crore (June). Recommendation: plan inventory around steady demand and discount events, not a festival spike this data does not show.

## How I built this — step by step

### 1. Data source (honest note)
Clearly-labelled **realistic synthetic dataset** (12,000 orders, seeded for reproducibility) whose structure mirrors Kaggle Amazon/e-commerce sales datasets: `order_id, order_date, category, region, quantity, unit_price, discount_pct, sales, profit, rating, returned`. I am not claiming this is Amazon's real internal data. Every number here is computed from the included CSV, so anyone can verify the maths.

### 2. Cleaning and checks
- Confirmed 12,000 rows × 11 columns, **zero missing values, zero duplicate rows**.
- Checked `sales` is consistent with quantity × unit price after discount; `returned` is a clean 0/1 flag.
- Parsed `order_date` as a date for month trends and MoM measures.
- Kept one row per order as the grain — Power BI does the aggregating, not the source file.

### 3. Data model
- Imported `data/amazon_orders_cleaned.csv` into Power BI Desktop as a single fact table, `orders`. Category and region work as slicers directly from it.
- At this size a star schema is not needed yet; in a real company I would split dim_product / dim_region / dim_date (see next steps).
- The `.pbix` is built by importing the CSV; the DAX file in this repo is the real logic, which reads better than a binary.

### 4. DAX measures (`DAX_measures.dax`)
Measures, not calculated columns, so everything responds to slicers:
- `Total Sales = SUM(orders[sales])`, `Total Profit = SUM(orders[profit])`
- `Profit Margin % = DIVIDE([Total Profit],[Total Sales])` — DIVIDE avoids divide-by-zero when a slicer selects nothing.
- `Orders = COUNTROWS(orders)`, `Avg Order Value = DIVIDE([Total Sales],[Orders])`
- `Return Rate % = DIVIDE(SUM(orders[returned]),[Orders])`
- The measures that found the story: `Deep Discount Sales = CALCULATE([Total Sales], orders[discount_pct] >= 30)` and `Deep Discount Margin % = CALCULATE([Profit Margin %], orders[discount_pct] >= 30)`. CALCULATE changes filter context — exactly how you isolate one discount band inside a measure.
- `Sales MoM %` uses a variable for last month via `DATEADD(orders[order_date],-1,MONTH)` to stay readable.

### 5. Dashboard design choices
- KPI cards on top (sales, orders, AOV, margin, return rate) — what a manager reads first.
- Category bars sorted descending so Electronics' dominance is one glance.
- Discount-band margin chart with the negative bar in a warning colour — the −3.9% bar is the story, so the eye must land there.
- Region and month views for "where" and "when"; category/region slicers so follow-up questions need no rebuild.

### 6. Validation
Cross-checked headline numbers against the raw CSV outside Power BI: sales ₹7,05,01,532, profit ₹92,03,760, margin 13.1%. Dashboard and CSV agree.

## Files in this repo

| File | What it is |
|---|---|
| `dashboard.png` | Dashboard screenshot above |
| `DAX_measures.dax` | All 9 DAX measures + note on building the .pbix |
| `data/amazon_orders_cleaned.csv` | 12,000 orders × 11 columns, the data behind every number |
| `README.md` | This file |

## How to reproduce
1. Power BI Desktop → Get Data → Text/CSV → `data/amazon_orders_cleaned.csv`, load as table `orders`.
2. Create each measure from `DAX_measures.dax` (Modeling → New Measure).
3. KPI cards: Total Sales, Orders, Avg Order Value, Profit Margin %, Return Rate %.
4. Charts: category × Total Sales; margin by discount band (Deep Discount measures); region bars; month line.
5. Add category/region slicers and compare KPIs with the table above — they should match exactly.

## Skills demonstrated
Power BI dashboard design; DAX with CALCULATE / DIVIDE / DATEADD; modelling at order grain; discount and margin analysis; writing business recommendations from numbers; validating a dashboard against source data.

## What I learned
An average hides the problem. Overall margin of 13.1% looks fine — only splitting by discount band exposed the −3.9% cliff. I also learned why measures beat calculated columns: the deep-discount measures kept working under every slicer combination, which is what made the finding trustworthy. Same habit as my Devansh Retail internship dashboards: split the average until the problem shows itself.

## Limitations and next steps
- Synthetic data, so patterns (flat seasonality, near-identical category margins) are cleaner than real marketplace data. Real contribution margin needs returns cost, shipping and ad spend too.
- Single fact table; next step is a star schema with a date dimension for fully correct time-intelligence DAX.
- No customer dimension, so no repeat-purchase/cohort analysis yet — first thing I would add with real data.
- Next analysis: discount elasticity by category — does Electronics need deep discounts to sell, or does it sell anyway?

## 60-second interview explanation
"I built a Power BI sales dashboard on 12,000 e-commerce orders. I checked the data, modelled it as one fact table, and wrote DAX measures for sales, margin, return rate and deep-discount impact using CALCULATE. Headline is ₹7.05 crore sales at 13.1% margin, but the real finding is underneath: the 18% of orders discounted 30% or more lose money at −3.9% margin, while everything below 30% earns about 15.9%. Electronics is half of sales and returns are 7% regardless of discount, so I recommended capping blanket discounts and using targeted offers. I validated every dashboard number back against the CSV."

## LinkedIn post draft (reach format)
18% of orders got 30%+ discount.
Their profit margin? -3.9%.

I analysed 12,000 e-commerce orders in Power BI — Electronics drives 51% of ₹7.05 crore sales, but deep discounting quietly eats the profit.

Where do you draw the discount line in your business?

#DataAnalyst #PowerBI #Ecommerce
