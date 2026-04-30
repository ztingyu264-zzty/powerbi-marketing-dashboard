# Power BI Marketing Dashboard

## Overview

This project turns a synthetic e-commerce dataset into a Power BI marketing dashboard. It builds on the SQL E-commerce Sales Analysis project and focuses on dashboard design, data modeling, DAX measures, and business storytelling.

The dashboard helps analyze sales performance, channel efficiency, product performance, customer segments, and return risk.

## Dashboard Pages

### 1. Executive Summary

Purpose: Provide a high-level business overview.

Key visuals:

- Total Revenue
- Total Profit
- Profit Margin
- Total Orders
- Total Customers
- Average Order Value
- Revenue by Category
- Revenue by Channel
- Monthly Revenue Trend

### 2. Channel Performance

Purpose: Compare channel revenue, marketing spend, and efficiency.

Key visuals:

- Total Revenue
- Total Spend
- ROAS
- CPC
- ROAS by Channel
- Spend by Channel
- Revenue by Channel

### 3. Customer & Product Analysis

Purpose: Identify valuable customer segments, high-performing products, and return risk.

Key visuals:

- Revenue by Segment
- Return Rate by Category
- Top 10 Products by Revenue

## Data Model

The dashboard uses six tables:

| Table | Description |
|---|---|
| `customers` | Customer profile, segment, location, and signup date |
| `products` | Product name, category, unit price, and unit cost |
| `orders` | Order date, customer, channel, device, payment method, and status |
| `order_items` | Product-level order lines with quantity, revenue, cost, and profit |
| `returns` | Returned items, return reasons, and refund amounts |
| `marketing_spend` | Monthly marketing spend, impressions, and clicks by channel |

Core relationships:

- `customers[customer_id]` → `orders[customer_id]`
- `orders[order_id]` → `order_items[order_id]`
- `products[product_id]` → `order_items[product_id]`
- `order_items[order_item_id]` → `returns[order_item_id]`

## DAX Measures

Key measures include:

```DAX
Total Revenue =
SUM(order_items[line_revenue])
```

```DAX
Total Profit =
SUM(order_items[line_profit])
```

```DAX
Profit Margin =
DIVIDE([Total Profit], [Total Revenue])
```

```DAX
Total Orders =
DISTINCTCOUNT(orders[order_id])
```

```DAX
Average Order Value =
DIVIDE([Total Revenue], [Total Orders])
```

```DAX
Return Rate =
DIVIDE([Returned Items], [Sold Items])
```

```DAX
ROAS =
DIVIDE([Total Revenue], [Total Spend])
```

```DAX
CPC =
DIVIDE([Total Spend], [Total Clicks])
```

```DAX
CTR =
DIVIDE([Total Clicks], [Total Impressions])
```

## Key Insights

- Audio and Office are the strongest revenue categories.
- Accessories is a healthy category because it combines strong margin with low return risk.
- Referral generates the highest revenue, but Direct has the strongest ROAS.
- Paid channels such as Meta Ads, Paid Search, and TikTok Ads require optimization before additional budget increases.
- Small Business customers show strong value and retention potential.
- Higher discounts reduce profitability and should be used selectively.

## Skills Demonstrated

- Power BI data import from SQL Server
- Power Query data type cleaning
- Data modeling and relationship management
- DAX measure creation
- KPI card design
- Channel efficiency analysis
- ROAS and CPC calculation
- Customer segment analysis
- Product ranking visualization
- Dashboard storytelling

## Files

| File / Folder | Description |
|---|---|
| `PowerBI_Marketing_Dashboard.pbix` | Power BI dashboard file |
| `README.md` | Project documentation |
| `screenshots/` | Dashboard screenshots |

## Limitations

This project uses a synthetic e-commerce dataset. The dashboard should be presented as a portfolio practice project, not as real company data.

Future improvements could include:

- Using a real public e-commerce dataset
- Adding a proper date table
- Adding cohort retention analysis
- Adding RFM customer segmentation
- Improving dashboard styling and layout consistency
- Publishing the dashboard to Power BI Service

