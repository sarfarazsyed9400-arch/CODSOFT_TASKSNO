# Task 3: Data Visualization Dashboard

**Internship:** CodSoft Data Analytics Internship  
**Author:** C J Syed Sarfaraz (BE AIML)

---

## Goal

Turn the cleaned e-commerce retail dataset (`11,814` orders × `18` columns) into clear, publication-ready charts using **Matplotlib** and **Seaborn**, build a **self-contained interactive Plotly HTML dashboard**, and prepare a **Power BI-ready dataset and beginner guide** so stakeholders can explore sales performance effortlessly.

---

## Dataset & Scope Rules

- **Source File Used:** [`Task1/data/cleaned/cleaned_data.csv`](../Task1/data/cleaned/cleaned_data.csv) (reused directly from Task 1 without duplicating raw data)
- **Date Range:** `2024-01-01` to `2026-06-30` (`2026` ends in June — YoY comparisons use the fair **H1: Jan–Jun** window)
- **Revenue & Active Order Scope:** Unless showing order statuses (`Chart 5`), charts exclude `Cancelled` (`1,178`) and `Returned` (`997`) orders (`18.41%` / `$252,733.42`) and report on **`9,639` Active Orders** (`$1,145,293.37` net revenue, `$118.82` AOV). Every chart subtitle explicitly states its scope.
- **Ratings Scope:** `customer_rating` is intentionally `NaN` for non-delivered and unrated orders; rating charts use **rated deliveries only** (`is_rated == True`, `5,846` orders).

---

## Tools Used

- **Python 3.11** (`.venv`)
- **Pandas & NumPy** (data aggregation, pivot tables, active/rated filtering)
- **Matplotlib & Seaborn** (12 publication-ready static PNG charts in [`Task3/outputs/figures/`](outputs/figures/))
- **Plotly** (self-contained offline HTML dashboard at [`Task3/outputs/dashboard/sales_dashboard.html`](outputs/dashboard/sales_dashboard.html))
- **Power BI Desktop (Bonus Prep)** ([`Task3/powerbi/powerbi_data.csv`](powerbi/powerbi_data.csv) & [`Task3/powerbi/POWERBI_GUIDE.md`](powerbi/POWERBI_GUIDE.md))

---

## Charts Created (`Task3/outputs/figures/`)

| # | File | Chart Type | What It Shows |
| :---: | :--- | :--- | :--- |
| **KPI** | `00_kpi_summary.png` | KPI Summary Cards | Total Active Net Revenue (`$1,145,293.37`), Active Orders (`9,639`), and AOV (`$118.82`) |
| **1** | `01_revenue_by_category.png` | Vertical Bar Chart | Sorted net revenue & share across 8 categories (Electronics leads at `$307,846` / `26.9%`) |
| **2** | `02_top10_cities_revenue.png` | Horizontal Bar Chart | Top 10 shipping cities led by Abu Dhabi (`$88,494`) and Dubai (`$74,851`) |
| **3** | `03_monthly_revenue_yoy.png` | Multi-Line YoY Chart | Monthly net revenue (`2024` vs `2025` vs `2026 H1`) with shaded Jan–Jun fair comparison band |
| **4** | `04_monthly_order_count.png` | Dual Line Chart | Monthly Active vs Total Booked order counts (`Jan 2024 – Jun 2026`, avg `321` active/month) |
| **5** | `05_order_status_share.png` | Donut Chart | Order status split across all `11,814` orders (`54.8%` Delivered, `18.4%` Cancelled/Returned) |
| **6** | `06_payment_method_share.png` | Donut Chart | Balanced `15.9%`–`17.1%` split across 6 payment methods (`9,639` active orders) |
| **7** | `07_distributions_amount_rating.png` | Histogram + Bar | Right-skewed `net_amount_usd` (median `$70.52` vs mean `$118.82`) & 1–5 star ratings (`3.90` avg) |
| **8** | `08_scatter_price_vs_net_amount.png` | Scatter Plot | `unit_price_usd` vs `net_amount_usd` colored by category (diagonal bands = qty `1–5`) |
| **9** | `09_revenue_country_by_category.png` | Stacked Bar Chart | Net revenue across 7 countries (`$153.8k`–`$173.1k`) split by product category |
| **10** | `10_heatmap_month_year_revenue.png` | Calendar Heatmap | Year × Month revenue grid highlighting Aug/Oct 2025 peaks (`$43.8k`/`$43.3k`) and 2026 cutoff |
| **11** | `11_boxplot_net_amount_by_category.png` | Boxplot | Order-value spread and medians sorted descending (`$188` Electronics down to `$24` Grocery) |

### Featured Visualizations

![Executive KPI Summary](outputs/figures/00_kpi_summary.png)

![Net Revenue by Product Category](outputs/figures/01_revenue_by_category.png)

![Monthly Net Revenue YoY Trend](outputs/figures/03_monthly_revenue_yoy.png)

![Order Status Share](outputs/figures/05_order_status_share.png)

![Monthly Net Revenue Heatmap](outputs/figures/10_heatmap_month_year_revenue.png)

---

## How to Open the Interactive HTML Dashboard

1. Navigate to [`Task3/outputs/dashboard/sales_dashboard.html`](outputs/dashboard/sales_dashboard.html) in Windows File Explorer.
2. **Double-click** `sales_dashboard.html` — it opens directly in Chrome, Edge, or any browser with **no Python server and no internet required** (Plotly.js is bundled inside the file).
3. Use the dropdown filters (**Country**, **Product Category**, **Order Year**, and **Revenue Scope**) to dynamically update all 4 KPI cards and 6 interactive charts.

---

## Power BI Bonus (In Progress)

- **Power BI-Ready CSV:** [`Task3/powerbi/powerbi_data.csv`](powerbi/powerbi_data.csv) (`11,814` rows × `23` columns, including `month_start_date`, `year_month`, `month_name`, `is_active_order`, and `is_cancelled_or_returned`)
- **Beginner-Friendly Setup Guide:** [`Task3/powerbi/POWERBI_GUIDE.md`](powerbi/POWERBI_GUIDE.md) (step-by-step installation, Power Query types, 4 exact DAX measures, 7–8 visuals, and screenshot checklist)

---

## How to Run the Notebook

From the repository root:

```powershell
.\.venv\Scripts\Activate.ps1
jupyter nbconvert --to notebook --execute --inplace Task3/notebooks/task3_visualization.ipynb
```

Or open [`Task3/notebooks/task3_visualization.ipynb`](notebooks/task3_visualization.ipynb) in VS Code / JupyterLab using the `.venv` Python kernel and click **Run All**.

For a beginner-friendly guide to every chart type, function, and a 2–3 minute LinkedIn video script, see [`Task3/WALKTHROUGH.md`](WALKTHROUGH.md).
