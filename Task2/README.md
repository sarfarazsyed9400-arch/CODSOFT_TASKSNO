# Task 2: Exploratory Data Analysis (EDA)

**Internship:** CodSoft Data Analytics Internship  
**Author:** C J Syed Sarfaraz (BE AIML)

---

## Goal

Explore the cleaned e-commerce transactions dataset (`11,814` rows × `18` columns) using descriptive statistics, distribution analysis, time-series trends, correlation/relationship checks, IQR outlier detection, and `groupby` business summaries to uncover actionable patterns and prepare insights for **Task 3 (Dashboard)** and **Task 4 (Customer Analysis)**.

---

## Dataset

- **Source File Used:** [`Task1/data/cleaned/cleaned_data.csv`](../Task1/data/cleaned/cleaned_data.csv) (the cleaned output from **Task 1**, loaded directly without duplicating the CSV)
- **Original Dataset:** **Messy E-Commerce Sales Dataset 2026** on Kaggle — https://www.kaggle.com/datasets/afaqkhan091/messy-e-commerce-sales-dataset-2026
- **Coverage:** `11,814` valid orders across `3,374` customers from `2024-01-01` to `2026-06-30`.
- **Rating Note:** `customer_rating` is intentionally `NaN` for non-delivered (`Pending`, `Shipped`, `Cancelled`, `Returned`) and unrated orders; rating analysis uses only the `5,846` rated orders (`is_rated == True`).

---

## Tools Used

- **Python 3.11** (`.venv`)
- **Pandas & NumPy** (descriptive stats, correlations, IQR bounds, `groupby` summaries)
- **Matplotlib & Seaborn** (histograms with KDE, count plots, line charts, heatmaps, scatter plots, boxplots)
- **Jupyter Notebook** ([`Task2/notebooks/task2_eda.ipynb`](notebooks/task2_eda.ipynb))

---

## What Each Notebook Section Does

1. **Import Libraries & Quick Look:** Loads `cleaned_data.csv`, parses `order_date`, checks `.head()`, `.shape`, and `.dtypes`.
2. **Descriptive Statistics:** Computes `mean`, `median`, `mode`, `std`, `min`, `max`, and quartiles for numeric columns plus `.value_counts()` shares for categorical features.
3. **Distributions & Skewness:** Measures skewness and plots histograms/KDEs for numeric features and count plots for categories, payment methods, countries, and order statuses.
4. **Trends Over Time & Seasonality:** Plots monthly order volume and net revenue (`Jan 2024 – Jun 2026`) plus a fair **H1 (Jan–Jun)** Year-over-Year comparison (`2024` vs `2025` vs `2026`).
5. **Relationships Between Variables:** Builds a correlation matrix & heatmap, scatter plots (`unit_price_usd` vs `quantity`, `discount_percent` vs `net_amount_usd`), and category/country boxplots.
6. **Outliers & Unusual Patterns:** Applies the `1.5 × IQR` rule to `unit_price_usd`, `quantity`, and `net_amount_usd`, verifies whether flagged points are errors or legitimate orders, and highlights unusual business patterns.
7. **Business Questions (Groupby Summaries):** Answers 8 key business questions with tables saved to [`Task2/outputs/tables/`](outputs/tables/).
8. **Key Findings Summary:** Distills the top findings into executive bullet points.

---

## Key Findings & Visual Highlights

- **Electronics drives `27.0%` of revenue (`$377,574.84`)** via a high Average Order Value (`$258.44`), whereas **Home & Kitchen** leads unit volume (`3,179` units) and **Grocery** sells `3,007` units for only `$46,618.18` (`$32.35` AOV).
- **Discounts do not lift units ordered:** Average quantity stays flat (`1.99`–`2.08` units) across `0%`–`25%` discounts, while average net order value drops from `$128.28` (`0%`) to `$86.75` (`25%`).
- **`18.41%` cancel/return rate:** `9.97%` of orders are `Cancelled` (`$139,470.17`) and `8.44%` are `Returned` (`$113,263.25`), reducing booked revenue (`$1,398,026.79`) by `$252,733.42` down to `$1,145,293.37` active net revenue (`$770,333.28` delivered-only).
- **All flagged IQR outliers are legitimate:** `415` unit price outliers (`> $186.30`) are valid Electronics items and `934` net amount outliers (`> $321.55`) are genuine multi-unit orders up to `$1,249.20`.

### Featured Charts

![Numeric Variable Distributions](outputs/figures/numeric_distributions.png)

![Monthly Order and Revenue Trends](outputs/figures/monthly_trends.png)

![Correlation Heatmap](outputs/figures/correlation_heatmap.png)

![Net Amount and Rating Boxplots by Category and Country](outputs/figures/boxplots_category_country.png)

---

## Bonus Business Report & Beginner Guide

- **Business Report:** [`Task2/REPORT.md`](REPORT.md)
- **Beginner Walkthrough & Video Script:** [`Task2/WALKTHROUGH.md`](WALKTHROUGH.md)
- **Saved Figures (`8` PNGs):** [`Task2/outputs/figures/`](outputs/figures/)
- **Saved Summary Tables (`11` CSVs):** [`Task2/outputs/tables/`](outputs/tables/)

---

## How to Run

From the repository root:

```powershell
.\.venv\Scripts\Activate.ps1
jupyter nbconvert --to notebook --execute --inplace Task2/notebooks/task2_eda.ipynb
```

Or open `Task2/notebooks/task2_eda.ipynb` in JupyterLab / VS Code with the `.venv` Python kernel and click **Run All**.
