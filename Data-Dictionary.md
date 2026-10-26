# 📖 Data Dictionary

This page documents the dataset behind the project: what each column means, how the data is structured, and the preparation steps applied.

[⬅ Back to Home](Home)

---

## 🗂️ Dataset Profile

| Property | Value |
|:--|:--|
| 📄 Source file | `data/pizza_sales.csv` |
| 🧾 Rows | **48,620** |
| 🧱 Columns | **12** (14 in the Excel workbook) |
| 📅 Date range | 01-01-2015 to 31-12-2015 |
| 🗓️ Days with orders | **358** |
| 🛒 Distinct orders | **21,350** |
| 🍕 Distinct pizza names | **32** |
| 🔑 Distinct pizza + size keys | **91** |
| ❓ Missing values | **0** |

---

## 🧱 Column Reference

| # | Column | Type | Example | Description |
|:-:|:--|:--|:--|:--|
| 1 | `pizza_id` | Integer | `1` | Unique ID of each order line (primary key) |
| 2 | `order_id` | Integer | `2` | Order number. One order can contain multiple lines |
| 3 | `pizza_name_id` | Text | `hawaiian_m` | Pizza identifier combined with size code |
| 4 | `quantity` | Integer | `1` | Number of pizzas on the line |
| 5 | `order_date` | Date | `01-01-2015` | Date the order was placed (`dd-mm-yyyy` in the CSV) |
| 6 | `order_time` | Time | `11:38:36` | Time the order was placed |
| 7 | `unit_price` | Decimal | `13.25` | Price of a single pizza in dollars |
| 8 | `total_price` | Decimal | `13.25` | `unit_price × quantity` |
| 9 | `pizza_size` | Text | `M` | Size code: S, M, L, XL, XXL |
| 10 | `pizza_category` | Text | `Classic` | Classic, Supreme, Veggie or Chicken |
| 11 | `pizza_ingredients` | Text | `Sliced Ham, Pineapple, Mozzarella Cheese` | Comma-separated ingredient list |
| 12 | `pizza_name` | Text | `The Hawaiian Pizza` | Customer-facing pizza name |

---

## ➕ Helper Columns Added in Excel

| Column | Purpose |
|:--|:--|
| `Total_orders` | Gives each line a fractional value so that summing it in a pivot table returns **distinct orders** (21,350) instead of order lines (48,620) |
| `order_day` | Day-of-week name derived from `order_date`, used for the daily trend chart |

> ⚠️ Because of the fractional approach, pivot totals can show tiny decimals (for example 21,349.9999). This is floating-point rounding, and the true value is **21,350**.

---

## 🏷️ Categorical Values

### Pizza categories (4)

| Category | Pizzas on menu | Examples |
|:--|:-:|:--|
| Classic | 8 | Classic Deluxe, Hawaiian, Pepperoni |
| Supreme | 9 | Brie Carre, Calabrese, Soppressata |
| Veggie | 9 | Five Cheese, Green Garden, Mediterranean |
| Chicken | 6 | Barbecue Chicken, Thai Chicken, California Chicken |
| **Total** | **32** | |

### Pizza sizes (5)

| Code | Label | Pizzas sold | Revenue share |
|:-:|:--|--:|--:|
| S | Small (shown as **Regular** in the Excel dashboard) | 14,403 | 21.77% |
| M | Medium | 15,635 | 30.49% |
| L | Large | 18,956 | 45.89% |
| XL | Extra Large | 552 | 1.72% |
| XXL | Double Extra Large | 28 | 0.12% |

---

## 🧹 Data Preparation Notes

| Step | Action | Result |
|:-:|:--|:--|
| 1 | **Completeness check** for nulls in all 12 columns | 0 missing values |
| 2 | **Date handling**: CSV dates are `dd-mm-yyyy`, so import with `SET DATEFORMAT dmy` or convert to `DATE` | Date functions (`DATENAME`, `DATEPART`) work correctly |
| 3 | **Time handling**: `order_time` stored as `TIME` | Hourly analysis possible with `DATEPART(HOUR, …)` |
| 4 | **Order counting**: use `COUNT(DISTINCT order_id)` in SQL and the `Total_orders` helper in Excel | Orders = 21,350 (not 48,620) |
| 5 | **Size labelling**: S relabelled as *Regular* in the Excel dashboard | Cleaner chart legends |
| 6 | **Row-level check**: `total_price = unit_price × quantity` | Revenue = $817,860.05 |

---

## 🔗 Key Relationships

- **One order → many lines.** 21,350 orders span 48,620 lines, an average of **2.28 lines per order**.
- **One line → one pizza and size.** A single line can have a quantity above 1, giving **49,574 pizzas** across all lines.
- **Revenue is additive at line level.** Summing `total_price` across all lines gives total revenue.

[➡ Next: KPI Framework](KPI-Framework)
