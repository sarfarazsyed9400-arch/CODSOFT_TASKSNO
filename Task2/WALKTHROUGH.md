# Task 2 Walkthrough: Beginner-Friendly EDA Guide & LinkedIn Video Script

This guide explains **every step** of `Task2/notebooks/task2_eda.ipynb`, every Pandas & Seaborn function used, how to read each chart type, and a ready-to-record **2–3 minute LinkedIn video script**.

---

## Part 1: Step-by-Step Guide & Functions Explained

### Section 1 — Loading Data & Visual Setup
- `pd.read_csv(DATA_PATH, parse_dates=["order_date"])`  
  **Why:** Loads our cleaned Task 1 dataset directly from `Task1/data/cleaned/cleaned_data.csv` (no duplicate CSV!) and tells Pandas to parse `order_date` immediately as a `datetime64` column instead of plain text.
- `sns.set_theme(style="whitegrid", palette="Set2")` & `plt.rcParams.update(...)`  
  **Why:** Sets one consistent, clean visual theme, readable font sizes, and color palette across every single chart.

---

### Section 2 — Descriptive Statistics
- `df[num_cols].describe().T`, `.median()`, `.mode()`  
  **Why:** Summarizes center (`mean`, `median`, `mode`) and spread (`std`, `min`, `25%`, `75%`, `max`). Comparing `mean` vs. `median` tells us right away whether a column is skewed by big orders (`$118.34` mean vs `$70.42` median for `net_amount_usd`).
- `df[col].value_counts()`  
  **Why:** Counts how many orders fall into each category (`Delivered` = `6,472`, `Cancelled` = `1,178`, `Returned` = `997`, etc.).

---

### Section 3 — Distributions & Skewness
- `df[num_cols].skew()`  
  **Why:** Measures asymmetry numerically. Positive skew (`+2.68` on `net_amount_usd`) means a long tail of big orders on the right; negative skew (`-0.91` on `customer_rating`) means most scores pile up at 4–5 stars on the right with a tail of 1–2 star reviews on the left.
- `sns.histplot(..., kde=True)` & `ax.axvline(...)`  
  **Why:** Plots a histogram (bars showing counts per bin) plus a smooth KDE density curve, with vertical dashed lines showing the mean and median.
- `sns.countplot(data=df, y=col, order=...)`  
  **Why:** Horizontal bar charts sorted from largest to smallest so category labels never overlap.

---

### Section 4 — Trends Over Time
- `df["order_date"].dt.to_period("M").astype(str)`  
  **Why:** Extracts `YYYY-MM` (`2024-01`, `2024-02`, ...) so we can group daily transactions into monthly totals.
- `sns.lineplot(data=yoy_monthly, x="order_month", y="net_amount_usd", hue="order_year")`  
  **Why:** Overlays `2024`, `2025`, and `2026 H1` on the same Jan–Dec axis so seasonal peaks (`August`, `October`) and dips (`February`, `November`) jump right out.

---

### Section 5 — Relationships Between Variables
- `df[num_cols].corr()` & `sns.heatmap(..., annot=True, cmap="coolwarm", center=0)`  
  **Why:** Computes Pearson correlation (`-1` to `+1`) between every pair of numeric columns. Remember: **correlation is not causation** — and here `unit_price_usd` (`+0.745`) correlates with `net_amount_usd` simply by arithmetic (`price × quantity × (1 - discount)`).
- `sns.regplot(...)` & `plt.scatter(...)`  
  **Why:** Plots individual orders as dots. Adding small jitter on discrete columns (`quantity`, `discount_percent`) prevents dots from stacking invisibly on top of each other, while `regplot` overlays a best-fit trendline.
- `sns.boxplot(...)`  
  **Why:** Compares distributions across categories and countries side-by-side (`Electronics` stands out clearly in `net_amount_usd`, while ratings look nearly identical across categories).

---

### Section 6 — Outlier Detection (IQR Method)
- `q1 = df[col].quantile(0.25)`, `q3 = df[col].quantile(0.75)`, `iqr = q3 - q1`  
  `lower = q1 - 1.5 * iqr`, `upper = q3 + 1.5 * iqr`  
  **Why:** Standard statistical rule to flag unusually high or low points without deleting them. Checking the flagged `415` unit-price outliers and `934` net-amount outliers revealed they are **genuine Electronics / multi-unit orders**, not errors — so we flag and keep them!

---

### Section 7 — Business Questions with `groupby()`
- `df.groupby(...).agg(...)`  
  **Why:** Splits the table into groups (by category, country, city, payment method, discount tier, status) and computes order counts, total units, total revenue, and average order value in one clean table.
- `df[df["is_rated"]].groupby("product_category")["customer_rating"].agg(...)`  
  **Why:** Filters strictly to rated orders (`5,846` rows) so `NaN` unrated orders never skew category ratings.

---

## Part 2: How to Read Each Chart Type

1. **Histogram with KDE (`numeric_distributions.png`):**  
   Height of each bar = how many orders fall in that range. The smooth KDE line shows the overall shape. If the tail stretches far to the right (`net_amount_usd`), it is **right-skewed** (mean > median).
2. **Boxplot (`outlier_boxplots.png`, `boxplots_category_country.png`):**  
   The box covers the middle **50%** of orders (`Q1` to `Q3`), the line inside the box is the **median**, the whiskers reach `1.5 × IQR`, and dots beyond the whiskers are **outliers**.
3. **Correlation Heatmap (`correlation_heatmap.png`):**  
   Dark warm red (`+1.0`) = move strongly together; dark cool blue (`-1.0`) = move opposite; pale neutral (`~0.0`) = no linear relationship (e.g., `discount_percent` vs `quantity` = `-0.01`).
4. **Line Chart (`monthly_trends.png`, `yoy_monthly_revenue.png`):**  
   Tracks change across time left-to-right. Peaks show high-demand months (`August 2025`: `$54.6k`), and overlapping lines compare the same calendar month across years.

---

## Part 3: 2–3 Minute LinkedIn Video Script Outline

**Target Length:** ~2 minutes 30 seconds  
**What to Show on Screen:**
1. `Task2/notebooks/task2_eda.ipynb` (Section 1–2 shape & descriptive stats)
2. `Task2/outputs/figures/numeric_distributions.png` (skewness & rating shape)
3. `Task2/outputs/figures/monthly_trends.png` & `yoy_monthly_revenue.png` (August peak, Feb dip, fair H1 comparison)
4. `Task2/outputs/figures/correlation_heatmap.png` & `scatter_relationships.png` (discount vs quantity = `r = -0.007`!)
5. `Task2/outputs/figures/outlier_boxplots.png` & `boxplots_category_country.png`
6. `Task2/REPORT.md` & GitHub `Task2/` folder

### Script
- **Hook (0:00 – 0:20):**  
  > "Hey everyone! I'm Syed, a BE AIML student continuing my **CodSoft Data Analytics Internship**. After cleaning 12,000+ e-commerce orders in Task 1, I just completed **Task 2: Exploratory Data Analysis (EDA)** — turning `11,814` clean rows into real business answers."
- **Revenue & Category Surprise (0:20 – 0:50):**  
  > *(Show `category_summary` / `boxplots_category_country.png`)*  
  > "First big takeaway: **volume doesn't equal revenue**. Home & Kitchen sells the most units (`3,179`), and Grocery sells over `3,000` units too — but **Electronics** brings in **`27%` of all revenue (`$377.5k`)** because its Average Order Value is **`$258.44`**, more than double the overall average of `$118.34`."
- **The Discount Myth & Cancel/Return Leakage (0:50 – 1:35):**  
  > *(Show `correlation_heatmap.png` and `scatter_relationships.png`)*  
  > "Second, I tested a classic business assumption: *do bigger discounts make customers buy more items?* Looking at the data, the correlation between discount percent and quantity is **`-0.007`** — basically zero! Average quantity stays at ~`2.0` units whether discount is `0%` or `25%`, while average revenue per order drops from `$128` to `$87`. On top of that, **`18.41%` of orders are cancelled or returned**, putting **`$252.7k`** of booked revenue at risk."
- **Outliers & Seasonality (1:35 – 2:10):**  
  > *(Show `outlier_boxplots.png` and `monthly_trends.png`)*  
  > "Using the IQR rule, I flagged `934` high-value order outliers — and instead of blindly deleting them, I checked them: they're genuine 3-to-5 unit Electronics and Home & Kitchen orders up to `$1,249`! And on time trends, **August 2025** peaked at `$54.6k`, while comparing H1 (`Jan–Jun`) fairly across 2024–2026 keeps us from misreading partial-year 2026 data."
- **Outro (2:10 – 2:30):**  
  > *(Show `Task2/REPORT.md` and GitHub repo)*  
  > "I wrapped everything up in a business report (`REPORT.md`), saved all 8 charts and 11 summary tables, and pushed it to GitHub. Next up: **Task 3 — Data Visualization Dashboard**! Drop any feedback below."
