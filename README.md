# Retail Store Analysis (SQL Project)

## Project Objective
To analyse a retail store's customers, products and orders using SQL, and answer business questions about revenue, top products and customer behaviour.

## Tools
- PostgreSQL
- SQL Shell (psql)
- Notepad (data cleaning)

## Database Tables
| Table | Contents |
|---|---|
| customers | Customer details, age bracket and city |
| product | Product name, category and price |
| orders | Order date, customer and total amount |
| order_items | Products, quantity and unit price per order |

## Questions Answered (30)
- Filtering and sorting customers and orders
- Revenue totals and counts
- Joins across all four tables
- Customer spending and product performance
- City and category revenue
- Ranking and repeat customers

## SQL Skills Used
Joins, aggregate functions, GROUP BY, HAVING, subqueries, CTEs, CASE and window functions.

## How to Run
1. Create a database in PostgreSQL.
2. Run the DROP and CREATE TABLE statements from `Retail_Store_Analysis_Project.sql`.
3. Load the files from the `data` folder using the `\copy` commands in the script.
4. Run the queries.

## Data Notes
- Before loading, blank rows and an extra trailing comma were removed, and the files were saved as UTF-8.
- `orders.total_amount` does not match the sum of `order_items` for the same order. Order-based queries total $104,338.09, while item-based queries total $248,226.77, so the two should not be compared directly.

