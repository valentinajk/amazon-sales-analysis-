# Amazon Sales Analysis

Cleaned Amazon India product data with SQL and built an interactive Power BI dashboard (DAX) to find the best-value products. Developed a **Value Score** metric that combines product rating and discount.

## What this project does
- Cleans the raw product data with SQL (stored in the `.db` files)
- Builds an interactive Power BI dashboard with DAX measures
- Defines a Value Score to rank products by rating and discount

## Quick facts from the cleaned data (`cl amazon.csv`, 1,465 rows)
- Three categories make up almost all rows: Electronics (526), Computers & Accessories (453), Home & Kitchen (448).
- The average discount is about 48%, and the average rating is about 4.1 out of 5.
- Discount and rating are weakly negatively related (correlation about -0.16): heavier discounts do not mean better-rated products.
- Computers & Accessories has the deepest average discount (about 54%); Office Products has the shallowest (about 12%).

## Files
| File | Description |
|---|---|
| `amazon sales analysis.pbix` | Power BI dashboard |
| `amazon sales analysis.db` | SQL database used for cleaning |
| `cl amazon.csv` | Cleaned dataset |
| `dupe amazon.db` | Working copy used while handling duplicates |

## Tools
SQL, Power BI, DAX
