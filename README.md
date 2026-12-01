# CodSoft Data Analytics Internship — Portfolio Repository

**Intern:** C J Syed Sarfaraz (BE AIML)  
**Repository:** [CODSOFT_TASKSNO](https://github.com/sarfarazsyed9400-arch/CODSOFT_TASKSNO)

---

## Tasks Overview

| Task | Topic | Status | Folder |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Cleaning & Preprocessing | ✅ **Completed** | [`Task1/`](Task1/README.md) |
| **Task 2** | Exploratory Data Analysis (EDA) | ⏳ Coming soon | — |
| **Task 3** | Data Visualization Dashboard | ⏳ Coming soon | — |
| **Task 4** | Customer Data Analysis | ⏳ Coming soon | — |
| **Task 5** | Web Data Extraction & Analysis | ⏳ Coming soon | — |

---

## Task 1 Highlights (Data Cleaning & Preprocessing)

- **Dataset:** [Messy E-Commerce Sales Dataset 2026 (Kaggle)](https://www.kaggle.com/datasets/afaqkhan091/messy-e-commerce-sales-dataset-2026)
- **Raw → Cleaned:** `12,180` rows → `11,814` verified orders across `18` analysis-ready columns
- **Key Fixes:** Removed 180 exact duplicates, dropped 186 invalid `Quantity <= 0` rows, standardized 20 payment variants & 24 country variants, safely parsed 5 mixed date formats (`YYYY-MM-DD`, `MM-DD-YYYY`, `DD/MM/YYYY`, `DD MMM YYYY`, `YYYY/MM/DD`), handled missing values with documented rationale, and engineered `gross_amount_usd`, `net_amount_usd`, `order_year`, `order_month`, and `is_rated`.
- **Walkthrough & Video Script:** See [`Task1/WALKTHROUGH.md`](Task1/WALKTHROUGH.md)
- **Notebook:** [`Task1/notebooks/task1_data_cleaning.ipynb`](Task1/notebooks/task1_data_cleaning.ipynb)

---

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
