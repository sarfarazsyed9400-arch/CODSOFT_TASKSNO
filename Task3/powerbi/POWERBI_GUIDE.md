# Beginner-Friendly Power BI Desktop Guide — Task 3 Dashboard

**Author:** C J Syed Sarfaraz (BE AIML, CodSoft Data Analytics Internship)  
**Input Data File:** [`Task3/powerbi/powerbi_data.csv`](powerbi_data.csv) (`11,814` rows × `23` columns)

This step-by-step guide walks you through building the **interactive Power BI bonus dashboard** on **Windows** from scratch — even if you are opening Power BI Desktop for the very first time.

---

## Step 1: Install Power BI Desktop (Free on Windows)

1. Open the **Microsoft Store** app on Windows (press the **Windows key**, type `Microsoft Store`, and press Enter).
2. Search for **`Power BI Desktop`**.
3. Click **Get** / **Install** (it is 100% free — you do **not** need a paid Pro account or work email to build dashboards locally and save `.pbix` files).
   - *Alternative:* Download the installer directly from [powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/en-us/desktop/).
4. Open **Power BI Desktop**. If a sign-in pop-up appears, click **Close (`X`)** or **"Maybe later"** — you can work completely offline.

---

## Step 2: Import `powerbi_data.csv`

1. On the Home ribbon (top toolbar), click **Get data** → **Text/CSV**.
2. Browse to your repository folder:  
   `Desktop\Task 1\Task3\powerbi\powerbi_data.csv`
3. Click **Open**. A preview window will appear showing `File Origin: 65001: Unicode (UTF-8)` and `Delimiter: Comma`.
4. **Important:** Click **Transform Data** (not *Load* yet!) so we can verify every column's data type cleanly.

---

## Step 3: Check Data Types in Power Query

Inside the **Power Query Editor**, check the small icon next to each column header:

| Column(s) | Required Type | Icon | Why |
| :--- | :--- | :--- | :--- |
| `order_date`, `month_start_date` | **Date** | Calendar | Lets Power BI plot smooth monthly time series |
| `year_month`, `month_name`, `order_id`, `customer_id`, `product_category`, `product_name`, `payment_method`, `shipping_city`, `country`, `order_status` | **Text** | `ABC` | Categorical labels and IDs |
| `quantity`, `order_year`, `order_month` | **Whole Number** | `123` | Integer counts and calendar numbers |
| `unit_price_usd`, `discount_percent`, `gross_amount_usd`, `net_amount_usd` | **Decimal Number** (or Fixed Decimal) | `1.2` / `$` | Exact dollar amounts |
| `customer_rating` | **Decimal Number** | `1.2` | Keeps non-delivered orders as `null` (blank), never `0`! |
| `is_active_order`, `is_cancelled_or_returned`, `is_rated` | **True/False** | `T/F` | Clean boolean flags for DAX measures |

### Quick Fix for `month_name` Sort Order (So Months Go Jan → Dec, Not Alphabetical!)
1. Click **Close & Apply** (top-left of Power Query Editor) to load the table into Power BI.
2. Switch to **Data view** (the table icon on the far-left sidebar) and select the `powerbi_data` table.
3. Click the **`month_name`** column header.
4. In the top **Column tools** ribbon, click **Sort by column** → choose **`order_month`**.
   - *Why:* Without this step, Power BI sorts month names alphabetically (`Apr, Aug, Dec...`) instead of `Jan, Feb, Mar...`!
5. Select **`net_amount_usd`** and set **Format** to **Currency (`$ English (United States)`)** with `2` decimal places.

---

## Step 4: Create the 4 Core DAX Measures

Switch back to **Report view** (the bar-chart icon on the far-left sidebar).  
In the **Data** pane on the right, right-click **`powerbi_data`** → click **New measure**, paste each formula below one by one, and press **Enter**.

> **Why we use `is_active_order = TRUE()`:** Cancelled and Returned orders are excluded from revenue and active order counts by default so we never overstate realized sales.

### 1. Total Revenue
```dax
Total Revenue = 
CALCULATE(
    SUM(powerbi_data[net_amount_usd]),
    powerbi_data[is_active_order] = TRUE()
)
```
- **Format:** Currency (`$`), `2` decimal places (or `0` for clean card display).  
- **Expected Result (Unfiltered):** **`$1,145,293.37`**

### 2. Total Orders
```dax
Total Orders = 
CALCULATE(
    COUNTROWS(powerbi_data),
    powerbi_data[is_active_order] = TRUE()
)
```
- **Format:** Whole number with comma separator (`#,##0`).  
- **Expected Result (Unfiltered):** **`9,639`**

### 3. Average Order Value (AOV)
```dax
Average Order Value = 
DIVIDE([Total Revenue], [Total Orders], 0)
```
- **Format:** Currency (`$`), `2` decimal places.  
- **Expected Result (Unfiltered):** **`$118.82`**

### 4. Cancel/Return Rate
```dax
Cancel/Return Rate = 
DIVIDE(
    CALCULATE(
        COUNTROWS(powerbi_data),
        powerbi_data[is_cancelled_or_returned] = TRUE()
    ),
    COUNTROWS(powerbi_data),
    0
)
```
- **Format:** Percentage (`0.00%` — click the **`%`** button in **Measure tools**).  
- **Expected Result (Unfiltered):** **`18.41%`**

---

## Step 5: Build These 7–8 Visuals

Click an empty spot on the report canvas before adding each new visual (otherwise you will overwrite the selected visual!).

### Visuals 1–4: Top KPI Cards (4 separate **Card** visuals)
- Add a **Card** visual from the Visualizations pane.
- Drag **`Total Revenue`** into **Fields**.
- Repeat for **`Total Orders`**, **`Average Order Value`**, and **`Cancel/Return Rate`**.
- *Tip:* Under **Format your visual → Visual → Callout value**, set font size to `28 pt` bold and turn on **Category label** (`11 pt`).

### Visual 5: Monthly Net Revenue Trend (**Line chart**)
- **X-axis:** `month_name` (or `month_start_date` for continuous timeline)
- **Y-axis:** `Total Revenue`
- **Legend:** `order_year` (shows `2024`, `2025`, and `2026` side by side!)
- **Subtitle tip:** Add subtitle *"Active Orders (excl. Cancelled & Returned) — Note: 2026 ends in June"*.

### Visual 6: Net Revenue by Category (**Stacked / Clustered bar chart**)
- **Y-axis:** `product_category`
- **X-axis:** `Total Revenue`
- Turn on **Data labels** under *Format your visual* so exact dollar values show at the end of each bar.

### Visual 7: Order Status Share (**Donut chart**)
- **Legend:** `order_status`
- **Values:** Drag `order_id` → click dropdown → **Count** (shows all `11,814` orders across `Delivered`, `Shipped`, `Pending`, `Cancelled`, `Returned`).

### Visual 8: Revenue by Country (**Filled Map** or **Clustered column chart**)
- **Option A (Map):** Select **Map** (or **Filled Map**), drag `country` to **Location**, and `Total Revenue` to **Bubble size** / **Color saturation**. *(Requires internet connection for Bing/Azure Maps; if offline or blocked, use Option B!)*
- **Option B (Column/Bar Chart — works 100% offline):** Select **Clustered bar chart**, set **Y-axis** = `country`, **X-axis** = `Total Revenue`, and drag `Total Orders` to **Tooltips**.

### Visual 9 (Optional Bonus): Top 10 Cities by Revenue (**Clustered bar chart**)
- **Y-axis:** `shipping_city`, **X-axis:** `Total Revenue`.
- In the **Filters** pane → expand `shipping_city` → set **Filter type** to **Top N** → **Top `10`** → **By value:** drag `Total Revenue` → click **Apply filter**.

### Interactive Slicers (Place on Left Sidebar or Top Bar)
Add **3 Slicer** visuals so anyone can filter the entire page interactively:
1. **`order_year`** (Format → Slicer settings → **Tile** or **Dropdown**)
2. **`product_category`** (Format → Slicer settings → **Dropdown** or **Vertical list**)
3. **`country`** (Format → Slicer settings → **Dropdown**)

---

## Step 6: Recommended Page Layout & Color Palette

Arrange your `16:9` canvas like a clean executive dashboard:

```text
+-----------------------------------------------------------------------+
|  HEADER: E-Commerce Retail Sales Dashboard (2024–2026 H1)             |
|  Subtitle: Active Orders excl. Cancelled & Returned | 2026 ends Jun   |
+-------------+---------------------------------------------------------+
|  SLICERS    |  [Card: $1.15M]  [Card: 9,639]  [Card: $118.82] [18.41%]|
|  - Year     +-----------------------------+---------------------------+
|  - Category |  Line Chart:                |  Bar Chart:               |
|  - Country  |  Monthly Revenue YoY        |  Revenue by Category      |
|             +-----------------------------+---------------------------+
|             |  Donut Chart:               |  Map or Bar Chart:        |
|             |  Order Status Share         |  Revenue by Country /     |
|             |                             |  Top 10 Cities            |
+-------------+-----------------------------+---------------------------+
```

### Cohesive Color Palette (Matches Task 3 Python Charts)
Copy these hex codes into **Format your visual → Colors**:
- **Primary Deep Navy:** `#1B4965` (Main KPIs, `2025` line, Electronics)
- **Primary Teal:** `#2A7B88` (Bars, Active Orders)
- **Emerald Green:** `#2A9D8F` (`Delivered` slice, AOV accent)
- **Soft Sky Blue:** `#5FA8D3` (`2024` line, `Shipped`)
- **Warm Amber:** `#F4A261` (`Pending`)
- **Accent Coral:** `#E76F51` (`2026 H1` line, `Cancelled` / Cancel Rate alert)
- **Canvas Background:** `#F1F5F9` (Light Slate Gray) with **White (`#FFFFFF`)** visual backgrounds and rounded borders (`8 px`).

---

## Step 7: Save the `.pbix` and Capture Screenshots for GitHub

1. Save your Power BI project inside the `Task3/powerbi/` folder:  
   **File → Save As →** `Desktop\Task 1\Task3\powerbi\ecommerce_sales_dashboard.pbix`
2. To capture clean screenshots for your README and LinkedIn post:
   - Press **`F11`** (or click **View → Fit to page**) and hide the right-side panes (click the small `>>` arrows on *Filters*, *Visualizations*, *Data*) so the canvas fills your screen cleanly.
   - Press **`Win + Shift + S`** (Windows Snipping Tool) and drag around the full dashboard canvas.
   - Save two screenshots into `Task3/powerbi/`:
     - `powerbi_dashboard_overview.png` (unfiltered full view)
     - `powerbi_dashboard_filtered.png` (filtered to e.g. `Electronics` or `UAE` to prove interactivity!)
3. Commit and push your `.pbix` and screenshots to GitHub:
   ```powershell
   git add Task3/powerbi/
   git commit -m "Add Power BI dashboard (.pbix) and screenshots for Task 3"
   git push origin main
   ```
