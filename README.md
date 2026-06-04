# Superstore Sales Analysis

Exploratory data analysis (EDA) on the Sample Superstore retail dataset using **pandas**, focusing on profitability, regional performance, and the relationship between discounts and profit. Built with object-oriented Python (classes & inheritance) for reusable analysis.

## 🎯 Project Goal

Identify which product categories, regions, and customer segments drive profit — and which cause losses — and turn raw numbers into actionable business insights.

## 📊 Dataset

- **Source:** [Sample Superstore](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (Kaggle)
- **Size:** 9,994 rows × 21 columns
- **Period:** 2014–2017, US retail sales

## 🔍 Key Findings

- Profit margin of **~12%** — average for retail, with room to improve
- **Tables, Bookcases, and Supplies** sub-categories operate at a **net loss**
- Profit turns sharply negative once **discount exceeds ~30%**
- **West** and **East** are the most profitable regions; **Central** underperforms
- 18.7% of all orders are unprofitable

## 🧮 Techniques Demonstrated

| Topic | What's covered |
|-------|---------------|
| **pandas basics** | reading data, `.info()`, `.describe()`, missing-value checks |
| **Filtering** | boolean masking, multi-condition filters, `.isin()`, string filters |
| **GroupBy** | single & multi-column grouping, `.agg()`, `.unstack()` |
| **Visualization** | bar charts, scatter plots (matplotlib/seaborn) |
| **OOP** | analysis wrapped in classes, with inheritance |

## 📁 Repository Structure

```
superstore-sales-analysis/
├── data/
│   └── Sample-Superstore.csv
├── notebooks/
│   └── superstore_analysis.ipynb
└── README.md
```

## 🛠️ Tools

Python 3 · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## 🚀 How to Run

```bash
git clone https://github.com/yusufedali7/superstore-sales-analysis.git
cd superstore-sales-analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/superstore_analysis.ipynb
```

## 📝 What I Learned

Translating raw sales data into business questions, applying pandas grouping and filtering to find loss drivers, and structuring analysis code with object-oriented Python.

---

*Yusuf Edalı | Management Information Systems @ Sakarya University*
