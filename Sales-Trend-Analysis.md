# 📈 Sales Trend Analysis

This page examines **when** the restaurant sells: by day of week, hour of day, month and quarter. These patterns are the foundation for staffing, scheduling and promotion decisions.

[⬅ Back to Home](Home) · [⬅ SQL Query Walkthrough](SQL-Query-Walkthrough)

---

## 🎯 Trend Highlights

| Dimension | Peak | Low | Gap |
|:--|:--|:--|:--|
| 📅 Day of week | **Friday**: 3,538 orders | **Sunday**: 2,624 orders | Friday is **35% higher** |
| ⏰ Hour of day | **12 PM**: 2,520 orders | **9–10 AM** (near zero) | Lunch is the busiest hour |
| 🗓️ Month | **July**: $72,558 | **October**: $64,028 | Spread of **13.3%** |
| 📊 Quarter | **Q2**: $208,370 | **Q4**: $199,124 | Q4 is **4.4% below** Q2 |

---

## 📅 1. Daily Trend: Orders by Day of Week

| Day | Orders | Share of orders | Position |
|:--|--:|--:|:-:|
| Monday | 2,794 | 13.1% | 6th |
| Tuesday | 2,973 | 13.9% | 5th |
| Wednesday | 3,024 | 14.2% | 4th |
| Thursday | 3,239 | 15.2% | 2nd |
| **Friday** | **3,538** | **16.6%** | **1st** |
| Saturday | 3,158 | 14.8% | 3rd |
| Sunday | 2,624 | 12.3% | 7th |
| **Total** | **21,350** | **100%** | |

**Observations**

- 📈 Orders build steadily from Monday to **Friday**, which is the strongest day by a clear margin.
- 🍻 **Friday and Saturday together generate 6,696 orders (31.4%)** of weekly volume.
- 📉 **Sunday is the weakest day** with 2,624 orders, even though Saturday is strong.
- 🗓️ Monday to Friday accounts for **15,568 orders (72.9%)**, and the weekend for **5,782 (27.1%)**.

---

## ⏰ 2. Hourly Trend: Orders by Hour

| Hour | Orders | Share | Pattern |
|:--|--:|--:|:--|
| 09:00 | 1 | 0.0% | Pre-opening |
| 10:00 | 8 | 0.0% | Pre-opening |
| 11:00 | 1,231 | 5.8% | 🔼 Opening ramp-up |
| **12:00** | **2,520** | **11.8%** | 🌞 **Lunch peak** |
| 13:00 | 2,455 | 11.5% | 🌞 Lunch peak |
| 14:00 | 1,472 | 6.9% | 🔽 Afternoon dip |
| 15:00 | 1,468 | 6.9% | 🔽 Afternoon dip |
| 16:00 | 1,920 | 9.0% | 🔼 Early evening build |
| 17:00 | 2,336 | 10.9% | 🌆 Dinner peak |
| **18:00** | **2,399** | **11.2%** | 🌆 **Dinner peak** |
| 19:00 | 2,009 | 9.4% | 🔽 Tapering |
| 20:00 | 1,642 | 7.7% | 🔽 Tapering |
| 21:00 | 1,198 | 5.6% | 🔽 Winding down |
| 22:00 | 663 | 3.1% | 🌙 Late night |
| 23:00 | 28 | 0.1% | 🌙 Closing |
| **Total** | **21,350** | **100%** | |

**Observations**

- 🌞 **Lunch (12:00–13:59)** generates **4,975 orders (23.3%)**.
- 🌆 **Dinner (17:00–18:59)** generates **4,735 orders (22.2%)**.
- ⚡ Those four hours produce **9,710 orders, or 45.5%** of the day's volume.
- 😴 The **14:00–15:59 dip** averages 1,470 orders per hour, about **42% below** the lunch peak.
- 🕙 Hours 9 and 10 together record only **9 orders**, so effective trading starts at **11 AM**.

---

## 🗓️ 3. Monthly Revenue Trend

| Month | Revenue ($) | vs monthly average ($68,155) |
|:--|--:|--:|
| January | 69,793 | +2.4% |
| February | 65,160 | −4.4% |
| March | 70,397 | +3.3% |
| April | 68,737 | +0.9% |
| May | 71,403 | +4.8% |
| June | 68,230 | +0.1% |
| **July** | **72,558** | **+6.5%** |
| August | 68,278 | +0.2% |
| September | 64,180 | −5.8% |
| **October** | **64,028** | **−6.1%** |
| November | 70,395 | +3.3% |
| December | 64,701 | −5.1% |

**Observations**

- ☀️ **July is the strongest month**, with May and March close behind.
- 🍂 **September and October** form a soft patch, the two weakest months.
- 🎄 December falls back to $64,701, which is **8.1% below November**.
- Monthly revenue stays within a fairly tight band of **±6.5%** around the average, so demand is stable through the year.

---

## 📊 4. Quarterly Revenue Trend

| Quarter | Revenue ($) | Share of year | vs Q1 |
|:--|--:|--:|--:|
| Q1 (Jan–Mar) | 205,350.00 | 25.1% | n/a |
| **Q2 (Apr–Jun)** | **208,369.75** | **25.5%** | +1.5% |
| Q3 (Jul–Sep) | 205,016.20 | 25.1% | −0.2% |
| **Q4 (Oct–Dec)** | **199,124.10** | **24.3%** | −3.0% |
| **Total** | **817,860.05** | **100%** | |

**Observations**

- Revenue is almost evenly split across quarters, so there is **no strong seasonality**.
- **H1 (Jan–Jun): $413,720 (50.6%)** versus **H2 (Jul–Dec): $404,140 (49.4%)**.
- Q4 is the only quarter more than 3% off the Q1 baseline, which makes it a candidate for **seasonal promotions**.

### Q1 Size Mix (from Query 8)

| Size | Q1 Sales ($) | % of Q1 |
|:--|--:|--:|
| L | 95,229.65 | 46.37% |
| M | 61,159.00 | 29.78% |
| S | 45,384.25 | 22.10% |
| XL | 3,289.50 | 1.60% |
| XXL | 287.60 | 0.14% |

The Q1 size mix is almost identical to the full-year mix (Large 45.9%, Medium 30.5%), so **size preferences are stable across the year**.

---

## 🧭 Operational Implications

| Finding | Suggested action |
|:--|:--|
| Friday and Saturday are strongest | Schedule the largest crews and prep extra dough and toppings |
| Sunday is the weakest day | Introduce a family or "Sunday special" deal |
| 12–2 PM and 5–7 PM drive 45.5% of orders | Stagger breaks, add delivery drivers, pre-prep during 11 AM |
| 2–4 PM dip (about 1,470 orders per hour) | Run time-limited offers to lift demand |
| 9–10 AM has about zero orders | Delay opening prep or staffing until about 10:30 |
| Q4 softness (−4.4% vs Q2) | Plan festive and seasonal campaigns for October–December |

[⬅ SQL Query Walkthrough](SQL-Query-Walkthrough) · [➡ Next: Product and Category Performance](Product-and-Category-Performance)
