# CodSoft Data Analytics Internship — Portfolio Repository

**Intern:** C J Syed Sarfaraz (BE AIML)  
**Repository:** [CODSOFT_TASKSNO](https://github.com/sarfarazsyed9400-arch/CODSOFT_TASKSNO)

---

## Tasks Overview

| Task | Topic | Status | Summary & Folder |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning & Preprocessing | ✅ **Completed** | Cleaned `12,180` messy Kaggle e-commerce rows → `11,814` verified orders ([`Task1/`](Task1/README.md)) |
| **Task 2** | Exploratory Data Analysis (EDA) | ✅ **Completed** | Explored distributions, trends, IQR outliers, correlations, and 8 business questions with a full business report ([`Task2/`](Task2/README.md)) |
| **Task 3** | Data Visualization Dashboard | ✅ **Completed** | Built 12 Matplotlib/Seaborn charts, an offline interactive Plotly HTML dashboard, and Power BI prep & DAX guide — Power BI `.pbix` bonus in progress ([`Task3/`](Task3/README.md)) |
| **Task 4** | Customer Data Analysis | ⏳ Coming soon | — |
| **Task 5** | Web Data Extraction & Analysis | ⏳ Coming soon | — |

---

## Task Highlights

### Task 1 — Data Cleaning & Preprocessing
- **Dataset:** [Messy E-Commerce Sales Dataset 2026 (Kaggle)](https://www.kaggle.com/datasets/afaqkhan091/messy-e-commerce-sales-dataset-2026)
- **Raw → Cleaned:** `12,180` rows → `11,814` verified orders across `18` analysis-ready columns
- **Walkthrough & Notebook:** [`Task1/WALKTHROUGH.md`](Task1/WALKTHROUGH.md) | [`Task1/notebooks/task1_data_cleaning.ipynb`](Task1/notebooks/task1_data_cleaning.ipynb)

### Task 2 — Exploratory Data Analysis (EDA)
- **Key Insights:** Electronics generates `27.0%` of booked revenue (`$377,574.84`, `$258.44` AOV); flat discounts (`0%`–`25%`) do not increase unit quantity (`r = -0.007`); `18.41%` of orders are cancelled or returned (`$252,733.42` at risk); all `415` price and `934` net-amount IQR outliers are legitimate high-ticket orders.
- **Notebook, Report & Walkthrough:** [`Task2/notebooks/task2_eda.ipynb`](Task2/notebooks/task2_eda.ipynb) | [`Task2/REPORT.md`](Task2/REPORT.md) | [`Task2/WALKTHROUGH.md`](Task2/WALKTHROUGH.md)

### Task 3 — Data Visualization Dashboard
- **Key Visuals & Insights:** Active operations (`9,639` orders, excl. `18.41%` Cancelled/Returned) generated **`$1,145,293.37`** (`$118.82` AOV, `$70.52` median), led by Electronics (`26.9%`) and Home & Kitchen (`19.7%`), peaking in August 2025 (`$43.8k`). Rating satisfaction averages `3.90 / 5.0` across `5,846` rated deliveries.
- **Deliverables:** [`Task3/notebooks/task3_visualization.ipynb`](Task3/notebooks/task3_visualization.ipynb) | [`Task3/outputs/dashboard/sales_dashboard.html`](Task3/outputs/dashboard/sales_dashboard.html) | [`Task3/powerbi/POWERBI_GUIDE.md`](Task3/powerbi/POWERBI_GUIDE.md) *(Power BI `.pbix` bonus being added)* | [`Task3/WALKTHROUGH.md`](Task3/WALKTHROUGH.md)

---

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
