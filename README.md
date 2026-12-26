# Amazon E-commerce Sales Analysis (Power BI)

By **Arijit Majumder** — fresher Data Analyst (MBA Data Analytics, EIILM Kolkata). Learning portfolio project.

**Tools:** Power BI, DAX, Excel

**Data source:** Clearly-labelled realistic synthetic dataset generated for this learning project (12,000 orders, seeded); structure mirrors Kaggle Amazon/e-commerce sales datasets. Insights are computed from the included CSV.

![Dashboard](dashboard.png)

## Key insights
- Total sales ₹7.05 crore across 12,000 orders; average order value ₹5,875.
- Electronics is the biggest category at ₹3.57 crore (50.6% of sales).
- Discounts of 30%+ cover 18.2% of orders but average profit margin there is -3.9% vs 15.9% below 30% discount — deep discounting destroys margin.
- Return rate is 7.0%; average rating 4.08 stars.
- Best month: Jun at ₹0.64 crore.

## Files
- `dashboard.png`
- `DAX_measures.dax`
- `data/amazon_orders_cleaned.csv`

## 60-second interview explanation
I built a Power BI-style sales dashboard on 12,000 e-commerce orders. I cleaned the data, modelled it as one fact table, and wrote DAX measures for sales, margin, return rate and deep-discount impact. The key finding is that discounts above 30% flip margin negative, so the business should cap blanket discounts and use targeted offers instead.

## LinkedIn post draft (reach format)
18% of orders got 30%+ discount.
Their profit margin? -3.9%.

I analysed 12,000 e-commerce orders in Power BI — Electronics drives 51% of ₹7.05 crore sales, but deep discounting quietly eats the profit.

Where do you draw the discount line in your business?

#DataAnalyst #PowerBI #Ecommerce
