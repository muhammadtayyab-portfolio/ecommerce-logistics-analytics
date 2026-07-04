# 🛒 E-Commerce & Logistics Operations Analytics — Case Study

A self-directed, end-to-end Data Analytics case study built on **messy, multi-format real-world data** (CSV, JSON, XML).  
No guided tutorials. No pre-cleaned datasets. Just raw data, business questions, and Python.

---

## 📌 Project Overview

**Role:** Data Analyst for a simulated UAE e-commerce & logistics operation  
**Goal:** Answer 34 business questions across Sales, Delivery, Courier Performance, and Time-based analysis  
**Dataset:** 3 intentionally messy files — missing values, duplicates, sentinel errors, mixed date formats, mismatched IDs across files

---

## 📂 Dataset

| File | Format | Description |
|------|--------|-------------|
| `orders.csv` | CSV | Order-level sales data (400+ rows, messy) |
| `couriers.json` | JSON | Courier/delivery partner master data |
| `deliveries.xml` | XML | Per-order delivery performance records |

> ⚠️ Data is **intentionally messy** — sentinel values (-999), mixed date formats, ~3% duplicate rows, missing payment status, XML fields as strings. Cleaning is part of the exercise.

Data files are included directly in the repo under `data/raw/`.

---

## 🧠 Skills Demonstrated

| Category | Concepts Used |
|----------|--------------|
| **Data Loading** | `pd.read_csv`, `json.load`, `xml.etree.ElementTree`, `pd.read_xml` |
| **Data Cleaning** | `.isna()`, `.dropna()`, `.fillna()`, `.drop_duplicates()`, `.replace()`, sentinel handling |
| **Data Types** | `pd.to_datetime(format='mixed')`, `pd.to_numeric`, type casting from XML strings |
| **Feature Engineering** | `pd.cut()`, quartile-based binning, `dt.to_period()` |
| **Aggregation** | `.groupby()`, `.agg()`, named aggregations, `.value_counts()` |
| **Merging** | `pd.merge()` — left/inner/outer joins across 3 files |
| **Pivot Tables** | `pd.pivot_table()`, `aggfunc`, `margins=True`, `.stack()/.unstack()` |
| **Correlation** | `.corr()`, interpreting correlation coefficients |
| **Time & Datetime** | `time.time()`, `datetime`, `timedelta`, `strftime`, epoch timestamps |
| **Ranking** | `.idxmax()`, `.sort_values()`, custom scoring formulas |

---

## 📊 Key Findings

1. **Ras Al Khaimah has the highest delivery delay rate (57.6%)** — more than half of all deliveries arrive late, posing significant churn risk
2. **Sharjah's high-value orders are disproportionately delayed** — delay rate jumps from 31% (low-spend) to 59% (high-spend), a 28-point gap
3. **Abu Dhabi is the strongest region** — highest average order value (1,368 AED) with one of the lowest delay rates (46%)

**Recommendation:** Prioritize logistics capacity in Ras Al Khaimah and Sharjah for high-value orders (1,819+ AED) to protect revenue and reduce churn risk.

---

## 📁 Repository Structure

```
├── E_Commerce_Logistics_Analysis.ipynb  # Full analysis notebook (34 questions)
├── data/
│   └── raw/
│       ├── orders.csv
│       ├── couriers.json
│       └── deliveries.xml
├── Business_Case_Study_Questions.md    # The 34 business questions (try it yourself!)
└── requirements.txt
```

---

## 🚀 Try It Yourself

Want to practice? The `Business_Case_Study_Questions.md` file has all 34 questions — no answers, just the brief. Same format as a real analyst assignment.

```bash
git clone https://github.com/YOUR_USERNAME/ecommerce-logistics-analytics
cd ecommerce-logistics-analytics
pip install -r requirements.txt
# Open Business_Case_Study_Questions.md and start solving!
```

---

## 🛠️ Setup

```bash
pip install -r requirements.txt
```

**requirements.txt:**
```
pandas>=2.0
numpy>=1.24
```

---

## 👤 About

Built by **Muhammad Tayyab** — Python Developer & Data Analyst based in UAE  
🔗 [LinkedIn]([https://linkedin.com/in/YOUR_PROFILE](https://www.linkedin.com/in/muhammad-tayyab-python-uae/)) | 🐙 [GitHub](https://github.com/muhammadtayyab-portfolio)
