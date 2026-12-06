# Business EDA Report: E-Commerce Retail Performance (2024–2026 H1)

**Prepared by:** C J Syed Sarfaraz (Data Analytics Intern, CodSoft)  
**Dataset:** Cleaned Task 1 output (`11,814` valid orders across `3,374` customers, `2024-01-01` to `2026-06-30`)  
**Source:** [Messy E-Commerce Sales Dataset 2026 (Kaggle)](https://www.kaggle.com/datasets/afaqkhan091/messy-e-commerce-sales-dataset-2026)

---

## Executive Headline

> **Across `11,814` valid orders totaling `$1,398,026.79` in booked net revenue (`$118.34` overall AOV), Electronics generates `27.0%` of revenue while blanket discounts fail to increase basket size and `18.41%` of orders are lost to cancellations and returns (`$252,733.42` at risk).**

---

## 1. Revenue Breakdown (All Booked vs. Active vs. Delivered)

To avoid overstating realized sales, we report revenue across three clear definitions:

| Revenue Scope | Orders | Share | Net Revenue (USD) |
| :--- | ---: | ---: | ---: |
| **All Booked Orders** (all 5 statuses) | 11,814 | 100.00% | `$1,398,026.79` |
| **Active Orders** (excl. `Cancelled` & `Returned`) | 9,639 | 81.59% | `$1,145,293.37` |
| **Delivered-Only Orders** (realized & completed) | 6,472 | 54.78% | `$770,333.28` |
| **Lost Orders** (`Cancelled` + `Returned`) | 2,175 | 18.41% | `$252,733.42` |

---

## 2. Top Findings

### 1. Category Revenue Is Driven by Ticket Size, Not Unit Volume
- **Electronics** is #1 in booked net revenue (`$377,574.84`, or `27.01%` of total) and #1 in active revenue (`$307,846.31`) because of its `$258.44` Average Order Value — even though it ranks 6th in unit volume (`2,999` units).
- **Home & Kitchen** sells the highest unit volume (`3,179` units, `$276,880.14` booked revenue), while **Books** (`3,090` units, `$64,276.74`) and **Grocery** (`3,007` units, `$46,618.18`) move high unit counts at low AOVs (`$42.82` and `$32.35`).

### 2. Discount Tiers Erode Revenue Without Lifting Quantity
- Correlation between `discount_percent` and `quantity` is **`r = -0.007`** (virtually zero).
- Across every discount tier, average quantity stays flat (`2.08` units at `0%`, `2.02` at `5%`, `2.06` at `10%`, `2.07` at `15%`, `2.06` at `20%`, and `1.99` at `25%`), while average net order amount falls steadily from **`$128.28`** (`0%`) to **`$86.75`** (`25%`).

### 3. Stable Global Demand with August/October Peaks & H1 Softening
- All 7 countries contribute balanced booked revenue (`$188.6k`–`$210.8k`), led by **UAE** (`$210,840.76`, AOV `$123.30`), **United Kingdom** (`$204,814.84`), and **Germany** (`$202,183.03`).
- Monthly revenue peaked in **August 2025** (`$54,616.33`, `428` orders) and hit its trough in **February 2026** (`$38,797.62`, `339` orders). Comparing the identical **H1 (Jan–Jun)** window across years shows steady order counts (`2,375` in 2024 → `2,344` in 2025 → `2,329` in 2026) with a mild `-3.3%` revenue decline (`$280,845.34` → `$271,669.41`).

### 4. Payment Mix Is Even, with PayPal Leading Revenue
- **Cash on Delivery** leads order volume (`2,041` orders, `17.28%`), followed closely by **PayPal** (`2,008` orders, `17.00%`). However, **PayPal** generates the highest booked net revenue (`$248,106.06`, AOV `$123.56`), whereas **UPI** has the lowest AOV (`$114.67`).

### 5. Customer Satisfaction Is Consistently Strong Across Segments
- Across the `5,846` rated deliveries, `customer_rating` averages **`3.90 / 5.0`** (median `4.0`, mode `5.0`, left-skewed `skew = -0.91`). **Electronics** leads slightly at `4.001` and **Books** sits lowest at `3.847`, with zero meaningful correlation (`|r| <= 0.022`) to price, quantity, or discount.

---

## 3. Outliers & Unusual Patterns

- **Legitimate High-Value Outliers (Retained):** Using the `1.5 × IQR` rule:
  - `unit_price_usd` flagged `415` upper outliers (`> $186.30`, `3.51%`, max `$249.84`) — **100% are valid Electronics items**.
  - `net_amount_usd` flagged `934` upper outliers (`> $321.55`, `7.91%`, max `$1,249.20`) — genuine 3–5 unit orders in Electronics (`422`), Home & Kitchen (`234`), Sports (`163`), Fashion (`89`), and Toys (`26`).
  - `quantity` has `0` outliers (bounded `1`–`5`). None are data errors, so all rows are preserved.
- **City-Level Concentration Anomaly:** **Abu Dhabi** (`$106,946.54`) and **Dubai** (`$93,128.54`) lead all cities by revenue simply because UAE orders flow through 2 cities, whereas US, UK, and India orders split across 3–4 cities each.
- **Persistent ~18.4% Cancel/Return Drag:** Cancel/return rates are uniformly high across categories (`17.20%` in Toys up to `19.36%` in Grocery) and countries (`17.84%` in India up to `18.98%` in Canada).

---

## 4. Practical Recommendations

1. **Replace Blanket Discounts with Minimum-Order Thresholds:** Since `5%`–`25%` discounts do not raise unit volume (`avg_quantity` stays ~`2.0`), shift from flat item discounts to conditional promotions (e.g., *"10% off when buying 3+ units or spending $150+"*) to protect margins and actually lift basket size.
2. **Target the `$252.7k` Cancel/Return Leakage:** Audit checkout friction and delivery SLAs for `Cash on Delivery` (`17.28%` of orders) and high-return categories like `Grocery` (`9.30%` return rate) and `Sports` (`9.01%` return rate). Even a 3-percentage-point drop in cancel/return rate would recover ~`$42k` in active revenue.
3. **Cross-Sell High-Volume Shoppers into Higher-AOV Categories:** Customers buying `Home & Kitchen`, `Books`, and `Grocery` already purchase high unit counts (`3,007`–`3,179` units). Bundle accessories or recommend `Electronics` / `Sports` add-ons at checkout to raise AOV without hurting satisfaction.
4. **Align Inventory & Campaigns with August/October Peaks:** Ramp up stock and ad spend ahead of **August** and **October** seasonal peaks, and run targeted retention campaigns during the **February** and **November** lulls.
