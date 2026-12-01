# Task 1 Walkthrough: Beginner-Friendly Guide & LinkedIn Video Script

This guide walks you through **every step** of `Task1/notebooks/task1_data_cleaning.ipynb`, explains **every Pandas function** used and *why* we chose it, and gives you a ready-to-use **2–3 minute LinkedIn video script**.

---

## Part 1: Step-by-Step Explanation of Every Pandas Function

### Section 1 — Loading the Data
- `pd.set_option("display.max_columns", 20)` / `pd.set_option("display.width", 120)`  
  **Why:** Stops Pandas from hiding middle columns with `...` when printing wide tables.
- `pd.read_csv(RAW_PATH)`  
  **Why:** Reads the CSV file from disk into a Pandas `DataFrame` (a 2D table of rows and columns).
- `raw_df.copy()`  
  **Why:** Makes an independent copy called `df` so our cleaning changes don't overwrite `raw_df`. Keeping `raw_df` intact lets us compare Before vs After at the end.

---

### Section 2 — Inspecting Structure
- `df.head()` and `df.tail()`  
  **Why:** Shows the first 5 and last 5 rows so you can visually spot formatting issues (like mixed date formats or weird country abbreviations) immediately.
- `df.shape`  
  **Why:** Returns `(rows, columns)` — here `(12180, 13)`.
- `df.dtypes` and `df.info()`  
  **Why:** Shows each column's data type (`int64`, `float64`, `str`/`object`) and how many non-null entries exist. Notice `Order_Date` came in as text (`str`), not a date!
- `df.describe(include="all").T`  
  **Why:** Computes summary statistics for numeric columns (mean, min, max, quartiles) *and* text columns (unique count, most frequent value). Transposing with `.T` makes wide tables much easier to read. Looking at `min` on `Quantity` immediately reveals `-1`!

---

### Section 3 — Identifying Data Quality Problems
- `df.isnull().sum()`  
  **Why:** Counts missing (`NaN`) values per column. Dividing by `len(df) * 100` gives the missing percentage so you know how severe each gap is.
- `df.groupby("Order_Status")["Customer_Rating"].agg(...)`  
  **Why:** Groups orders by status to check *why* `Customer_Rating` is missing. This revealed that `Pending`, `Shipped`, `Cancelled`, and `Returned` orders have **0** ratings — only `Delivered` orders can be rated!
- `df.duplicated().sum()` and `df.duplicated(subset=["Order_ID"]).sum()`  
  **Why:** Checks both full-row duplicates (180 rows) and duplicate primary keys (`Order_ID`).
- `df["Quantity"].value_counts(dropna=False).sort_index()`  
  **Why:** Counts how often each quantity appears, sorted numerically. This exposed 101 rows with `-1` and 91 rows with `0`.
- `s.str.strip()` and `s.str.contains(r"\s{2,}", regex=True)`  
  **Why:** Vectorized string checks to detect hidden leading/trailing spaces or double spaces inside text columns.
- `df["Order_Date"].str.match(pattern)`  
  **Why:** Tests regular-expression patterns on dates so we discover all **5** date formats (`YYYY-MM-DD`, `MM-DD-YYYY`, `DD/MM/YYYY`, `DD MMM YYYY`, `YYYY/MM/DD`) before parsing.

---

### Section 4 — Cleaning the Data
- `df.drop_duplicates().copy()`  
  **Why:** Removes the 180 exact duplicate rows so orders aren't double-counted in revenue or customer totals.
- `df[df["Quantity"] > 0].copy()`  
  **Why:** Boolean filtering to remove the 186 rows with invalid `Quantity <= 0`. Guessing a quantity for broken records would distort revenue metrics.
- `df[col].where(df[col].isna(), df[col].astype(str).str.strip())`  
  **Why:** Strips accidental whitespace from strings while keeping genuine `NaN` values as `NaN` (instead of turning `NaN` into the string `"nan"`).
- `df["Payment_Method"].map(payment_map)` and `df["Country"].map(country_map)`  
  **Why:** Maps all 20 messy payment variants into 6 clean labels and all 24 messy country variants into 7 clean country names. Using an explicit dictionary + `assert df[...].isna().sum() == 0` guarantees no unexpected variant slips through unnoticed.
- `df["Discount_Percent"].mode()[0]` and `.fillna(...)`  
  **Why:** Fills missing `Discount_Percent` values with `0.0` (the most common value and conservative assumption that no unrecorded discount was applied), and fills missing `Shipping_City` with `"Unknown"` so we never invent a city name.
- `pd.to_datetime(df.loc[mask, "Order_Date"], format=fmt)`  
  **Why:** Parses each of the 5 date formats with its *exact* format string! This is crucial because `MM-DD-YYYY` (`11-09-2024`) and `DD/MM/YYYY` (`19/08/2025`) use opposite day/month ordering — guessing blindly would swap months and days on ambiguous dates like `06-05-2024`.
- `.astype("int64")`, `.astype("float64")`, `.astype("category")`  
  **Why:** Ensures numbers support math cleanly and low-cardinality text columns use memory-efficient `category` dtypes.

---

### Section 5 & 6 — Preparing for Analysis & Summarizing
- `df.columns = [col.strip().lower() for col in df.columns]`  
  **Why:** Standardizes column names to `snake_case` (`order_id`, `unit_price_usd`, etc.) for clean coding in Tasks 2–4.
- `df.sort_values(["order_date", "order_id"]).reset_index(drop=True)`  
  **Why:** Orders transactions chronologically and resets the row index (`0` to `11813`) after dropping rows so there are no gaps in the index.
- Derived columns:
  - `gross_amount_usd = (quantity * unit_price_usd).round(2)`
  - `net_amount_usd = (gross_amount_usd * (1 - discount_percent / 100.0)).round(2)`
  - `order_year = df["order_date"].dt.year` / `order_month = df["order_date"].dt.month`
  - `is_rated = df["customer_rating"].notna()`
  **Why:** Pre-computes core revenue, time, and rating indicators used repeatedly in EDA, dashboards, and RFM customer segmentation.
- `assert ...`  
  **Why:** Automated sanity checks prove our cleaning rules held (unique IDs, positive quantities/prices, valid discounts, net ≤ gross).

---

### Section 7 — Saving the Cleaned CSV
- `df.to_csv(CLEANED_PATH, index=False)`  
  **Why:** Exports the cleaned DataFrame to `Task1/data/cleaned/cleaned_data.csv` without writing an extra unnamed index column.

---

## Part 2: 2–3 Minute LinkedIn Video Script Outline

**Target Length:** ~2 minutes 30 seconds  
**Visuals to show on screen:** Folder structure in VS Code → Raw CSV preview → Executed `task1_data_cleaning.ipynb` scrolling through key cells → Before vs After chart (`Task1/outputs/data_cleaning_summary.png`) → GitHub repo.

### 1. Hook (0:00 – 0:20)
> "Hey everyone, I'm Syed, a BE AIML student, and I just completed **Task 1** of my **CodSoft Data Analytics Internship** — Data Cleaning and Preprocessing! Today I want to show you how I turned a deliberately messy 12,000-row e-commerce dataset into clean, analysis-ready data using Python and Pandas."

### 2. The Problem / Messy Raw Data (0:20 – 0:50)
> *(Show raw dataset & Section 3 outputs in notebook)*  
> "Real-world datasets are never clean out of the box. When I audited this Kaggle e-commerce dataset, I found five major issues:
> 1. **180 exact duplicate orders**
> 2. **192 impossible negative or zero quantities** (`-1` and `0`)
> 3. **Over 1,200 missing discounts and shipping cities**, plus **6,150 missing customer ratings**
> 4. **20 different spellings for 6 payment methods** (like `UPI`, `upi`, `U.P.I`) and **24 variants for 7 countries**
> 5. **5 completely different date formats** mixed in one column — including both `MM-DD-YYYY` and `DD/MM/YYYY`!"

### 3. Smart Cleaning Decisions (0:50 – 1:40)
> *(Scroll through Section 4 in the notebook)*  
> "Instead of blindly dropping or filling everything, I made sure every cleaning decision had a business reason:
> - First, I removed exact duplicates and dropped the ~1.5% invalid `Quantity <= 0` rows so revenue numbers aren't distorted.
> - Second, I standardized all 20 payment variants and 24 country variants using clean mapping dictionaries.
> - Third — and this was my favorite insight — I checked *why* `Customer_Rating` was null. Turns out 100% of Pending, Shipped, Cancelled, and Returned orders have no rating! So instead of filling them with a fake 4-star median, I kept them as `NaN` and added an `is_rated` boolean flag.
> - Fourth, I parsed each of the 5 date formats explicitly so month and day never get swapped."

### 4. Feature Engineering & Before-vs-After Results (1:40 – 2:15)
> *(Show Section 5 & the Before vs After bar chart)*  
> "Next, I converted column names to `snake_case`, reset the index, and engineered `gross_amount_usd`, `net_amount_usd`, `order_year`, and `order_month` so this dataset is immediately ready for EDA and Customer Segmentation in Tasks 2 to 4. In the Before vs After summary, duplicates, invalid quantities, and actionable nulls are all down to **zero**, leaving **11,814** verified orders."

### 5. Outro & Call to Action (2:15 – 2:30)
> *(Show the GitHub repo)*  
> "Everything — the Jupyter notebook, cleaned CSV, and beginner walkthrough — is pushed to my GitHub repo. Thanks to CodSoft for the challenge, and stay tuned for Task 2: Exploratory Data Analysis! Link is in the post."
