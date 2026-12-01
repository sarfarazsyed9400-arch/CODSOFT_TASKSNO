# Task 1: Data Cleaning & Preprocessing

**Internship:** CodSoft Data Analytics Internship  
**Author:** C J Syed Sarfaraz (BE AIML)

---

## Goal

Load a deliberately messy real-world-style e-commerce dataset using Python, systematically audit its structure and data quality issues, clean and standardize every anomaly with documented justifications, engineer analysis-ready columns, and export a clean CSV (`Task1/data/cleaned/cleaned_data.csv`) ready for **Tasks 2–4**.

---

## Dataset

- **Name:** Messy E-Commerce Sales Dataset 2026
- **Source (Kaggle):** https://www.kaggle.com/datasets/afaqkhan091/messy-e-commerce-sales-dataset-2026
- **Raw File:** `Task1/data/raw/ecommerce_retail_transactions_raw.csv` (~1.17 MB, 12,180 rows × 13 columns)
- **Cleaned File:** `Task1/data/cleaned/cleaned_data.csv` (~1.2 MB, 11,814 rows × 18 columns)

### Why This Dataset Was Chosen
1. **Rich e-commerce schema:** Contains transaction IDs, customer IDs (3,374 unique customers), dates (`2024-01-01` to `2026-06-30`), product categories and names, quantities, unit prices, discounts, payment methods, cities, countries, order statuses, and ratings.
2. **Real messy issues:** Includes exact duplicates, missing values across numeric and categorical columns, impossible negative/zero quantities, 20+ inconsistent payment method strings, 24+ inconsistent country names, and 5 mixed date formats.
3. **Reusable for Tasks 2–4:** Ideal for Exploratory Data Analysis (Task 2), Visualization Dashboards (Task 3), and Customer Segmentation / RFM Analysis (Task 4).

---

## Tools Used

- **Python 3.11**
- **Pandas** & **NumPy** (data inspection, cleaning, transformations, sanity checks)
- **Matplotlib** & **Seaborn** (before-vs-after data quality chart)
- **Jupyter Notebook** (`Task1/notebooks/task1_data_cleaning.ipynb`)
- **Kaggle CLI** (automated dataset download)

---

## Step-by-Step Cleaning Summary

1. **Inspection:** Checked `.head()`, `.tail()`, `.shape`, `.dtypes`, `.info()`, and `.describe(include="all")` on the raw 12,180-row dataset.
2. **Audit of Issues:**
   - **Duplicates:** Found **180 exact duplicate rows** (all matching `Order_ID` duplicates).
   - **Invalid Numbers:** Found **192 rows** in raw data (**186** after deduplication) with impossible `Quantity <= 0` (`-1` and `0`) across all order statuses.
   - **Missing Values:**
     - `Discount_Percent`: 735 nulls raw (722 after deduplication)
     - `Shipping_City`: 502 nulls raw (494 after deduplication)
     - `Customer_Rating`: 6,150 nulls raw (5,968 after cleaning) — 100% of `Pending`, `Shipped`, `Cancelled`, and `Returned` orders have no rating, plus ~9.6% of `Delivered` orders are unrated.
   - **Inconsistent Text:** `Payment_Method` had **20** messy variants (e.g., `paypal`, `Pay Pal`, `U.P.I`, `CREDIT CARD`, `cod`), and `Country` had **24** messy variants (e.g., `usa`, `U.S.A`, `uk`, `U.K.`, `DE`, `IN`).
   - **Mixed Date Formats:** `Order_Date` mixed **5 formats** (`YYYY-MM-DD`, `MM-DD-YYYY`, `DD/MM/YYYY`, `DD MMM YYYY`, `YYYY/MM/DD`).
3. **Cleaning Decisions:**
   - Dropped 180 exact duplicates (`drop_duplicates()`).
   - Dropped 186 rows with `Quantity <= 0` (~1.55% of unique orders) because negative/zero purchase quantities are invalid and guessing quantities would bias revenue.
   - Stripped extra whitespace and mapped `Payment_Method` (20 → 6 categories) and `Country` (24 → 7 categories).
   - Imputed `Discount_Percent` nulls with `0.0` (mode / conservative assumption of no unrecorded discount) and `Shipping_City` nulls with `"Unknown"` (avoids fabricating city geography).
   - Intentionally kept `Customer_Rating` nulls as `NaN` so non-delivered/unrated orders do not receive fake ratings, and added an `is_rated` boolean flag.
   - Parsed each of the 5 `Order_Date` formats explicitly with `pd.to_datetime(..., format=...)` so `MM-DD-YYYY` and `DD/MM/YYYY` never swap month and day, and converted numeric/categorical dtypes properly.
4. **Preparation for Analysis:**
   - Renamed all columns to `snake_case`, sorted chronologically, and reset the index.
   - Created derived columns: `gross_amount_usd`, `net_amount_usd`, `order_year`, `order_month`, and `is_rated`.
   - Ran assertions verifying unique `order_id`, `quantity >= 1`, `unit_price_usd > 0`, `net_amount_usd <= gross_amount_usd`, and zero unexpected nulls.

---

## Before vs After Summary

| Metric | Before (Raw) | After (Cleaned) |
| :--- | :--- | :--- |
| Total Rows | 12,180 | 11,814 |
| Total Columns | 13 | 18 |
| Exact Duplicate Rows | 180 | 0 |
| Invalid Quantity (`<= 0`) | 192 | 0 |
| Actionable Nulls (excl. Rating) | 1,237 | 0 |
| Customer Rating Nulls (Unrated) | 6,150 | 5,968 (kept `NaN` intentionally) |
| Payment Method Variants | 20 | 6 |
| Country Variants | 24 | 7 |
| Order Date Dtype | `str` (5 mixed formats) | `datetime64[ns]` |

Output artifacts:
- Cleaned CSV: [`Task1/data/cleaned/cleaned_data.csv`](data/cleaned/cleaned_data.csv)
- Before/After table: [`Task1/outputs/before_after_summary.csv`](outputs/before_after_summary.csv)
- Visual chart: [`Task1/outputs/data_cleaning_summary.png`](outputs/data_cleaning_summary.png)

---

## How to Run

From the repository root:

```powershell
# 1. Activate virtual environment
.\.venv\Scripts\Activate.ps1

# 2. (Optional) Re-download raw dataset via Kaggle API
kaggle datasets download -d afaqkhan091/messy-e-commerce-sales-dataset-2026 -p Task1/data/raw --unzip

# 3. Execute the notebook top-to-bottom
jupyter nbconvert --to notebook --execute --inplace Task1/notebooks/task1_data_cleaning.ipynb
```

Or open `Task1/notebooks/task1_data_cleaning.ipynb` in JupyterLab / VS Code, select the `.venv` Python interpreter, and click **Run All**.
