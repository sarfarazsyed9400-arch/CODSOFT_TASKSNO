# CodSoft Data Analytics Internship — Portfolio Repository

**Intern:** C J Syed Sarfaraz (BE AIML)  
**Repository:** [CODSOFT_TASKSNO](https://github.com/sarfarazsyed9400-arch/CODSOFT_TASKSNO)

---

## Tasks Overview

| Task | Topic | Status | Summary & Folder |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning & Preprocessing | ✅ **Completed** | Cleaned `12,180` messy Kaggle e-commerce rows → `11,814` verified orders ([`Task1/`](Task1/README.md)) |
| **Task 2** | Exploratory Data Analysis (EDA) | ✅ **Completed** | Explored distributions, trends, IQR outliers, correlations, and 8 business questions with a full business report ([`Task2/`](Task2/README.md)) |
| **Task 3** | Data Visualization Dashboard | ⏳ Coming soon | — |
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

---

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
