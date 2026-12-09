# Task 3 Walkthrough: Chart Guide, Functions Explained & Video Script

This guide explains **when to use and how to read every chart type**, every Python & Plotly function used in [`Task3/notebooks/task3_visualization.ipynb`](notebooks/task3_visualization.ipynb) and [`Task3/outputs/dashboard/sales_dashboard.html`](outputs/dashboard/sales_dashboard.html), the **common visualization mistakes we avoided**, and a **2–3 minute LinkedIn video script**.

---

## Part 1: Guide to Every Chart Type (When to Use & How to Read)

| Chart Type | When to Use It | How to Read It | Example in Task 3 |
| :--- | :--- | :--- | :--- |
| **Vertical Bar Chart** | Comparing totals across `5–10` discrete categories | Taller bar = larger value; sorted left-to-right makes ranking instant | `01_revenue_by_category.png` |
| **Horizontal Bar Chart** | Ranking items with **long names** (like city + country labels) | Longer bar = larger value; top bar = #1 rank, bottom bar = #10 | `02_top10_cities_revenue.png` |
| **Stacked Bar Chart** | Comparing category totals across groups *and* showing part-to-whole composition | Total height = country revenue; colored segments = category mix | `09_revenue_country_by_category.png` |
| **Line Chart** | Showing continuous **change over time** (months, years) or YoY comparisons | Slopes show growth/decline; overlapping lines compare the same month across years | `03_monthly_revenue_yoy.png`, `04_monthly_order_count.png` |
| **Donut / Pie Chart** | Showing **part-to-whole shares** for `2–6` categories adding up to `100%` | Slice size = % share; center text highlights the grand total | `05_order_status_share.png`, `06_payment_method_share.png` |
| **Histogram (+ KDE)** | Seeing how a **continuous numeric column** is distributed (peaks, skew) | Bar height = order count in that price bucket; tail to the right = right-skewed | `07_distributions_amount_rating.png` |
| **Scatter Plot** | Exploring the **relationship between two numeric variables** | Each dot is one order (`unit_price` on X, `net_amount` on Y); color adds a 3rd dimension | `08_scatter_price_vs_net_amount.png` |
| **Heatmap** | Finding **patterns across two dimensions** (e.g., Year × Month) | Darker cell = higher revenue; blank gray cells = months with no data yet | `10_heatmap_month_year_revenue.png` |
| **Boxplot** | Comparing **median, spread (IQR), and outliers** across categories | Box = middle 50% of orders; center line = median; dots = high-value multi-unit orders | `11_boxplot_net_amount_by_category.png` |

---

## Part 2: Functions Used and Why

### Notebook Setup & Styling
- `sns.set_theme(style="whitegrid")` & `plt.rcParams.update({...})`  
  **Why:** Applies one clean white-grid look, consistent font sizes, and subtle gridlines across all 12 figures instead of repeating styling code in every cell.
- `apply_header(fig, title, subtitle)` (custom helper)  
  **Why:** Places a bold title above a muted gray subtitle cleanly on every figure so data scope (`Active Orders` vs `All Booked` vs `Rated Only`) is never forgotten.
- `mticker.StrMethodFormatter("${x:,.0f}")`  
  **Why:** Formats raw numbers like `300000` into readable `$300,000` currency tick labels.

### KPI Cards & Charts
- `patches.FancyBboxPatch(...)`  
  **Why:** Draws rounded executive KPI cards directly inside Matplotlib (`00_kpi_summary.png`) for the top-level summary.
- `ax.bar(...)` & `ax.barh(...)`  
  **Why:** Draws vertical and horizontal bar charts; looping over `bars` lets us place exact `$` and `%` labels on every bar.
- `ax.bar(..., bottom=bottom)`  
  **Why:** Builds the stacked bar chart (`09_revenue_country_by_category.png`) by stacking each category directly on top of the cumulative height of previous categories.
- `ax.plot(...)`, `ax.axvspan(...)`, `ax.annotate(...)`  
  **Why:** Plots time-series lines, shades the fair **H1 (Jan–Jun)** YoY window (`axvspan`), and adds clean callout arrows to peak/cutoff points (`Aug 2025` peak, `Jun 2026` end).
- `ax.pie(..., wedgeprops=dict(width=0.42, edgecolor="white"))`  
  **Why:** Turns a solid pie into a crisp **donut chart** with white slice dividers and room in the center for the total order count.
- `sns.histplot(..., kde=True)` & `ax.axvline(...)`  
  **Why:** Plots the order-value histogram with a smooth density curve plus vertical dashed lines showing why `mean ($118.82)` exceeds `median ($70.52)`.
- `ax.scatter(..., alpha=0.55)`  
  **Why:** Plots `9,639` individual orders with transparency (`alpha=0.55`) so dense clusters remain readable instead of turning into solid blobs.
- `df_active.pivot_table(...)` & `sns.heatmap(..., mask=hm_k.isna())`  
  **Why:** Reshapes rows into a `Year × Month` matrix and masks `Jul–Dec 2026` as empty gray cells instead of misleading `$0.0k` boxes.
- `sns.boxplot(...)`  
  **Why:** Summarizes thousands of orders per category into clean quartiles, medians, and high-value multi-unit tails.
- `fig.savefig(..., dpi=200, bbox_inches="tight")`  
  **Why:** Exports crisp, unclipped PNGs ready for READMEs, PowerPoint slides, and LinkedIn posts.

### Interactive Plotly Dashboard (`sales_dashboard.html`)
- `plotly.offline.get_plotlyjs()`  
  **Why:** Embeds the entire Plotly JavaScript library inside one `.html` file so double-clicking works **100% offline with no server**.
- `Plotly.react(divId, traces, layout, config)`  
  **Why:** Efficiently redraws only the changed data when the user switches Country, Category, Year, or Revenue Scope dropdowns.

---

## Part 3: Common Visualization Mistakes We Avoided

1. **Too many pie slices:** Never put 15–20 cities or products into a pie chart. We restricted donuts to `5` statuses and `6` payment methods, and used a sorted **horizontal bar chart** for the Top 10 cities.
2. **Misleading bar-chart axes:** Every bar chart starts its value axis at **`$0`** so bar lengths faithfully represent proportional revenue differences.
3. **Comparing partial-year 2026 against full-year 2025:** Since 2026 ends on `2026-06-30`, we shaded **H1 (Jan–Jun)** in Chart 3, labeled `2026 (Ends Jun)`, and masked `Jul–Dec 2026` in the heatmap instead of plotting zeros.
4. **Silent inclusion of Cancelled/Returned orders:** Cancelled and Returned orders (`18.41%`) were excluded from revenue charts by default *and explicitly disclosed* in every chart subtitle.
5. **Filling blank ratings with `0`:** Non-delivered orders have blank `customer_rating` by design; filling with `0` would falsely drag average rating down. We strictly used `is_rated == True` (`5,846` orders).
6. **Clashing colors & rotated overlapping labels:** We used one consistent 8-color palette across Matplotlib, Plotly, and the Power BI guide, and used horizontal bars where names are long.

---

## Part 4: 2–3 Minute LinkedIn Video Script Outline

**Target Length:** ~2 minutes 30 seconds  

### What to Show on Screen (Shot List)
1. **0:00 – 0:20:** [`Task3/outputs/figures/00_kpi_summary.png`](outputs/figures/00_kpi_summary.png) (or `Task3/README.md` top section)
2. **0:20 – 0:50:** [`01_revenue_by_category.png`](outputs/figures/01_revenue_by_category.png) and [`05_order_status_share.png`](outputs/figures/05_order_status_share.png)
3. **0:50 – 1:25:** [`03_monthly_revenue_yoy.png`](outputs/figures/03_monthly_revenue_yoy.png) and [`10_heatmap_month_year_revenue.png`](outputs/figures/10_heatmap_month_year_revenue.png)
4. **1:25 – 2:05:** Live demo of [`Task3/outputs/dashboard/sales_dashboard.html`](outputs/dashboard/sales_dashboard.html) opened directly in browser — click Country = `UAE`, Category = `Electronics`, and toggle Revenue Scope!
5. **2:05 – 2:30:** [`Task3/powerbi/POWERBI_GUIDE.md`](powerbi/POWERBI_GUIDE.md) + GitHub `Task3/` folder

### Script
- **Hook (0:00 – 0:20):**  
  > "Hi everyone! I'm Syed, a BE AIML student continuing my **CodSoft Data Analytics Internship**. After cleaning `11,814` e-commerce orders in Task 1 and uncovering insights in Task 2, I just completed **Task 3: Data Visualization Dashboard** — turning raw numbers into executive charts and a live interactive dashboard."
- **Revenue & Order Status Story (0:20 – 0:50):**  
  > *(Show KPI summary, Category Bar, and Order Status Donut)*  
  > "First rule of honest reporting: don't count cancelled or returned orders as realized revenue. Excluding the `18.4%` cancelled and returned orders leaves **`9,639` active orders** generating **`$1.15M` in net revenue** (`$118.82` AOV) — with **Electronics (`26.9%`)** and **Home & Kitchen (`19.7%`)** driving nearly half of all sales."
- **Fair Time Comparisons & Visual Best Practices (0:50 – 1:25):**  
  > *(Show YoY Line Chart & Calendar Heatmap)*  
  > "Next, on seasonality: **August 2025 (`$43.8k`)** and **October 2025 (`$43.3k`)** stand out clearly on the heatmap. And because our 2026 data ends in June, I highlighted the **Jan–Jun H1 window** on the YoY line chart and masked Jul–Dec 2026 in gray so nobody mistakes missing months for a crash!"
- **Interactive Plotly Dashboard Demo (1:25 – 2:05):**  
  > *(Switch to `sales_dashboard.html` in Chrome/Edge and filter)*  
  > "To make this truly interactive, I built a **self-contained Plotly HTML dashboard** — no backend server needed, just double-click to open. Watch how all 4 KPI cards and all 6 charts update instantaneously when I filter by Country like **UAE** or Category like **Electronics**, or toggle between Active and Booked orders."
- **Power BI Bonus & Outro (2:05 – 2:30):**  
  > *(Show `Task3/powerbi/` & GitHub `Task3/`)*  
  > "I also prepared a Power BI-ready dataset with date helper columns and a beginner-friendly DAX guide so I can publish the Power BI `.pbix` bonus next. Check out the full notebook, 12 charts, and HTML dashboard in my GitHub repo — feedback is always welcome!"
