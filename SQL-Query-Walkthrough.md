# 🗄️ SQL Query Walkthrough

This page explains the **logic and technique** behind each of the 13 business queries in `sql/Business_Queries.sql`. All queries are written in **T-SQL (SQL Server)** against a single table, `pizza_sales`.

[⬅ Back to Home](Home) · [⬅ KPI Framework](KPI-Framework)

---

## 🗺️ Query Map

| # | Business question | Key technique | Headline result |
|:-:|:--|:--|:--|
| 1 | Total Revenue | `SUM`, `CAST` | $817,860.05 |
| 2 | Average Order Value | `SUM / COUNT(DISTINCT)` | $38.31 |
| 3 | Total Pizzas Sold | `SUM` | 49,574 |
| 4 | Total Orders | `COUNT(DISTINCT)` | 21,350 |
| 5 | Average Pizzas per Order | Double `CAST` to `DECIMAL` | 2.32 |
| 6 | Daily order trend | `DATENAME(DW, …)` | Friday: 3,538 |
| 7 | Hourly order trend | `DATEPART(HOUR, …)` | 12 PM: 2,520 |
| 8 | Q1 sales by size | `DATEPART(QUARTER, …)`, subquery | Large: 46.37% |
| 9 | % of sales by category | Subquery for the grand total | Classic: 26.91% |
| 10 | % of sales by size | Subquery for the grand total | Large: 45.89% |
| 11 | Pizzas sold by category (February) | `MONTH()` filter | Classic: 1,178 |
| 12 | Top 5 best sellers | `TOP 5`, `ORDER BY DESC` | Classic Deluxe: 2,453 |
| 13 | Bottom 5 sellers | `TOP 5`, `ORDER BY ASC` | Brie Carre: 490 |

---

## 🔑 Core Techniques Explained

### 1️⃣ Counting orders with `COUNT(DISTINCT order_id)`

The table has **48,620 rows but only 21,350 orders**, because one order has several pizza lines. Any order-based metric (orders, AOV, basket size) must use `DISTINCT`.

```sql
COUNT(*)                  -- 48,620 (order lines)  ❌ for orders
COUNT(DISTINCT order_id)  -- 21,350 (real orders) ✅
```

### 2️⃣ Avoiding integer division with `CAST`

SQL Server divides integers as integers, so `49574 / 21350` returns `2`. Casting both sides to `DECIMAL(10,2)` preserves the fraction and returns `2.32`.

### 3️⃣ Percent-of-total with a scalar subquery

Queries 8, 9 and 10 calculate a share by dividing each group's total by the overall total, which is supplied by a subquery.

```sql
SUM(total_price) * 100 / (SELECT SUM(total_price) FROM pizza_sales)
```

The subquery returns a single value (the grand total of $817,860.05), so every group is compared to the same denominator.

### 4️⃣ Date and time functions

| Function | Used for | Example output |
|:--|:--|:--|
| `DATENAME(DW, order_date)` | Day-of-week name | `Friday` |
| `DATEPART(HOUR, order_time)` | Hour of day (0–23) | `12` |
| `DATEPART(QUARTER, order_date)` | Quarter number (1–4) | `1` |
| `MONTH(order_date)` | Month number (1–12) | `2` |

### 5️⃣ Ranking with `TOP N`

`TOP 5` combined with `ORDER BY … DESC` returns best sellers, and `ASC` returns the weakest. T-SQL uses `TOP`, while MySQL and PostgreSQL use `LIMIT`.

---

## 📈 Time-Based Queries (6, 7, 8)

### Query 6: Daily trend

```sql
SELECT DATENAME(DW, order_date) AS order_day,
       COUNT(DISTINCT order_id) AS total_orders
FROM pizza_sales
GROUP BY DATENAME(DW, order_date);
```

- **Logic:** group by weekday name and count distinct orders.
- **Note:** weekday names sort alphabetically by default, so use a `CASE` expression or `DATEPART(WEEKDAY, …)` if you need Monday–Sunday order.
- **Result:** Friday leads with 3,538 orders and Sunday trails with 2,624.

### Query 7: Hourly trend

```sql
SELECT DATEPART(HOUR, order_time) AS order_hour,
       COUNT(DISTINCT order_id)   AS total_orders
FROM pizza_sales
GROUP BY DATEPART(HOUR, order_time)
ORDER BY DATEPART(HOUR, order_time);
```

- **Logic:** extract the hour from `order_time` and count orders per hour.
- **Result:** orders run from 9:00 to 23:59, peaking at **12 PM (2,520)** and **1 PM (2,455)**. The dinner peak is **6 PM (2,399)**.

### Query 8: Q1 sales by size

```sql
SELECT pizza_size,
       CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_sales,
       CAST(SUM(total_price) * 100 /
           (SELECT SUM(total_price) FROM pizza_sales
            WHERE DATEPART(QUARTER, order_date) = 1) AS DECIMAL(10,2)) AS PCT
FROM pizza_sales
WHERE DATEPART(QUARTER, order_date) = 1
GROUP BY pizza_size
ORDER BY PCT DESC;
```

- **Logic:** the same `WHERE` filter appears in both the outer query and the subquery, so the percentage is relative to **Q1 only** (total $205,350.00), not the full year.
- **Reuse:** change `= 1` to `= 2`, `3` or `4` to analyse another quarter.

---

## 🍕 Mix and Performance Queries (9 to 13)

### Queries 9 and 10: Sales share by category and size

```sql
SELECT pizza_category,
       CAST(SUM(total_price) AS DECIMAL(10,2)) AS total_revenue,
       CAST(SUM(total_price) * 100 /
           (SELECT SUM(total_price) FROM pizza_sales) AS DECIMAL(10,2)) AS PCT
FROM pizza_sales
GROUP BY pizza_category;
```

- **Pattern:** identical structure, only the `GROUP BY` column changes (`pizza_category` vs `pizza_size`).
- **Check:** percentages in each result sum to **100%**.

### Query 11: Pizzas sold by category (February)

```sql
SELECT pizza_category, SUM(quantity) AS Total_Quantity_Sold
FROM pizza_sales
WHERE MONTH(order_date) = 2
GROUP BY pizza_category
ORDER BY Total_Quantity_Sold DESC;
```

- **Logic:** filtered to a single month (February: **3,961 pizzas**).
- **Full-year version:** remove the `WHERE` clause to get 49,574 pizzas across all four categories.

### Queries 12 and 13: Best and worst sellers

```sql
SELECT TOP 5 pizza_name, SUM(quantity) AS Total_Pizza_Sold
FROM pizza_sales
GROUP BY pizza_name
ORDER BY Total_Pizza_Sold DESC;   -- use ASC for the bottom 5
```

- **Logic:** aggregate quantity per pizza, sort, and keep five rows.
- **Result:** the top 5 sold **12,096 pizzas**, and the bottom 5 sold **4,272**.

---

## ⚙️ Best Practices Applied

| Practice | Where it's used |
|:--|:--|
| `DISTINCT` for entity counts | Queries 2, 4, 5, 6, 7 |
| `CAST` to `DECIMAL` for money and ratios | Queries 1, 5, 8, 9, 10 |
| Subquery for percent-of-total | Queries 8, 9, 10 |
| Meaningful aliases | All queries |
| `ORDER BY` for readable output | Queries 7, 8, 11, 12, 13 |

## 🔧 Possible Improvements

- Add `ORDER BY` to Queries 6 and 9 for consistent sorting.
- Rewrite percent-of-total with a window function: `SUM(SUM(total_price)) OVER ()`.
- Wrap frequently used queries in **views** for dashboard reuse.
- Add an index on `order_date` for faster date-filtered queries.

[⬅ KPI Framework](KPI-Framework) · [➡ Next: Sales Trend Analysis](Sales-Trend-Analysis)
