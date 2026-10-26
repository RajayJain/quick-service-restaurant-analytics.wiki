# 🧮 KPI Framework

This page defines the five core KPIs used in the project, shows how each is calculated in SQL, and explains what each one tells the business.

[⬅ Back to Home](Home) · [⬅ Data Dictionary](Data-Dictionary)

---

## 🎯 KPI Scorecard

| KPI | Value | Formula |
|:--|--:|:--|
| 💰 **Total Revenue** | **$817,860.05** | `SUM(total_price)` |
| 🧾 **Total Orders** | **21,350** | `COUNT(DISTINCT order_id)` |
| 🍕 **Total Pizzas Sold** | **49,574** | `SUM(quantity)` |
| 🛍️ **Average Order Value (AOV)** | **$38.31** | Revenue ÷ Orders |
| 📦 **Average Pizzas per Order** | **2.32** | Pizzas Sold ÷ Orders |

---

## 💰 1. Total Revenue

**Definition:** the total value of all sales across the year.

```sql
SELECT CAST(SUM(total_price) AS DECIMAL(10,2)) AS Total_Revenue
FROM pizza_sales;
```

| Measure | Value |
|:--|--:|
| Annual revenue | $817,860.05 |
| Average monthly revenue | about $68,155 |
| Highest month | July ($72,558) |
| Lowest month | October ($64,028) |
| Average revenue per pizza | about $16.50 |

**Why it matters:** this is the top-line number against which every other metric is judged.

---

## 🧾 2. Total Orders

**Definition:** the number of unique customer transactions.

```sql
SELECT COUNT(DISTINCT order_id) AS Total_Orders
FROM pizza_sales;
```

| Measure | Value |
|:--|--:|
| Total orders | 21,350 |
| Trading days with orders | 358 |
| Average orders per day | about 59.6 |
| Busiest single day | 27 Nov 2015 (115 orders) |

> ⚠️ `COUNT(*)` would return 48,620, which counts order *lines*. `DISTINCT` is essential because one order contains several rows.

---

## 🍕 3. Total Pizzas Sold

**Definition:** the total units sold, taking `quantity` into account.

```sql
SELECT SUM(quantity) AS Total_Pizza_Sold
FROM pizza_sales;
```

| Measure | Value |
|:--|--:|
| Total pizzas | 49,574 |
| Average per trading day | about 138 |
| Best-selling pizza | The Classic Deluxe Pizza (2,453) |

**Why it matters:** volume drives ingredient purchasing, kitchen capacity and staffing.

---

## 🛍️ 4. Average Order Value (AOV)

**Definition:** the average amount a customer spends per order.

```sql
SELECT SUM(total_price) / COUNT(DISTINCT order_id) AS Avg_Order_Value
FROM pizza_sales;
```

**Calculation:** $817,860.05 ÷ 21,350 = **$38.31**

**Why it matters:** AOV is the most direct lever for growth. Every extra **$1** of AOV across 21,350 orders adds roughly **$21,350** of annual revenue, without needing a single new customer.

---

## 📦 5. Average Pizzas per Order (Basket Size)

**Definition:** the average number of pizzas in each order.

```sql
SELECT CAST(CAST(SUM(quantity) AS DECIMAL(10,2)) /
       CAST(COUNT(DISTINCT order_id) AS DECIMAL(10,2)) AS DECIMAL(10,2))
       AS Avg_Pizzas_per_Order
FROM pizza_sales;
```

**Calculation:** 49,574 ÷ 21,350 = **2.32**

> 💡 The double `CAST` to `DECIMAL` is required. Dividing two integers in SQL Server returns an integer (2), which would hide the decimal.

---

## 🔗 How the KPIs Connect

```text
Total Revenue  =  Total Orders  ×  Average Order Value
  $817,860     =    21,350      ×       $38.31

Average Order Value  =  Pizzas per Order  ×  Price per Pizza
       $38.31        =       2.32         ×      about $16.50
```

| To grow revenue, you can… | Lever | What it takes |
|:--|:--|:--|
| Get more customers | ↑ Orders | Marketing, delivery reach, off-peak offers |
| Get customers to spend more | ↑ AOV | Upselling, premium pizzas, bundles |
| Get customers to buy more pizzas | ↑ Basket size | Multi-pizza deals |

---

## ✅ Validation

The SQL results were cross-checked against the Excel pivot tables on the KPI sheet: **revenue, orders, pizzas sold, AOV and basket size match exactly.**

[⬅ Data Dictionary](Data-Dictionary) · [➡ Next: SQL Query Walkthrough](SQL-Query-Walkthrough)
