# online-retail-analysis
Data Cleaning, Transformation &amp; Visualization of Online Retail Dataset using Python &amp; Pandas
# 🛒 Online Retail II — Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview

This project performs **end-to-end data analysis** on the Online Retail II dataset from Kaggle.
The dataset contains **1 million+ real transactions** from a UK-based online store (2009–2011).

### What I Did:
- ✅ Cleaned messy, real-world data
- ✅ Transformed raw data into meaningful features
- ✅ Visualized key business insights through 8 charts

---

## 📂 Dataset

- **Source:** [Kaggle — Online Retail II UCI](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
- **Size:** 1,067,371 rows × 8 columns
- **Period:** December 2009 – December 2011

| Column | Description |
|--------|-------------|
| Invoice | Order ID (starts with 'C' = cancelled) |
| StockCode | Product code |
| Description | Product name |
| Quantity | Number of items ordered |
| InvoiceDate | Date and time of order |
| Price | Price per unit (£) |
| Customer ID | Unique customer identifier |
| Country | Customer's country |

---

## 🧹 Data Cleaning Steps

| Step | Problem Found | Solution |
|------|--------------|----------|
| Duplicates | Repeated rows | `drop_duplicates()` |
| Cancelled Orders | Invoice starting with 'C' | Identified with flag, then removed |
| Description | Extra spaces, ALL CAPS, missing values | `str.strip()`, `str.title()`, `fillna()` |
| Quantity | Negative & zero values | Kept only `Quantity > 0` |
| Price | Zero & negative prices | Kept only `Price > 0` |
| Customer ID | Float type, 243k missing values | `fillna(0)`, `astype(int)` |
| InvoiceDate | Stored as text (object) | `pd.to_datetime()` |
| Country | Old names like 'EIRE', abbreviations like 'RSA' | `.replace()` with correct names |

---

## ⚙️ Transformation (Feature Engineering)

New columns created from existing data:

| New Column | How | Purpose |
|-----------|-----|---------|
| `Revenue` | Price × Quantity | Total money per order |
| `Year` | from InvoiceDate | Yearly analysis |
| `Month` | from InvoiceDate | Monthly trends |
| `Month_Name` | from InvoiceDate | Human readable |
| `Day_of_Week` | from InvoiceDate | Best day to sell |
| `Hour` | from InvoiceDate | Peak shopping hour |
| `Is_Weekend` | dayofweek >= 5 | Weekday vs weekend |
| `Price_Tier` | pd.cut() on Price | Budget / Low / Mid / Premium |
| `Is_Guest` | CustomerID == 0 | Guest vs registered customer |

---

## 📊 Visualizations & Key Insights

### 1. Monthly Revenue Trend
📌 **Insight:** November & December show highest revenue — Christmas shopping peak!

### 2. Top 10 Products by Revenue
📌 **Insight:** Home décor and gift items are the best sellers.

### 3. Revenue by Day of Week
📌 **Insight:** Thursday and Wednesday are peak days. Weekends are slow — this is a B2B store, businesses order on weekdays.

### 4. Revenue by Hour of Day
📌 **Insight:** 10 AM – 2 PM is the busiest time. Orders drop sharply after 3 PM.

### 5. Top 10 Countries (Excluding UK)
📌 **Insight:** Netherlands, Ireland, and Germany are top international customers.

### 6. Price Tier Distribution
📌 **Insight:** Mid-range products (£5–15) generate the most revenue.

### 7. Guest vs Registered Customers
📌 **Insight:** Registered customers spend more per order than guests — loyalty matters!

### 8. Yearly Revenue Comparison
📌 **Insight:** Revenue grew year over year showing business growth.

---

## 🛠️ Tools & Libraries Used

```python
import pandas as pd        # Data manipulation
import numpy as np         # Numerical operations
import matplotlib.pyplot   # Plotting
import seaborn as sns      # Advanced visualization
```

---

## 🚀 How to Run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
2. Rename it to `online_retail_II.csv`
3. Open `online_retail_notebook.ipynb` in Google Colab or Jupyter Notebook
4. Upload the CSV file
5. Run all cells in order

---

## 📁 Project Structure

```
online-retail-analysis/
│
├── online_retail_notebook.ipynb   # Main notebook — cleaning, transformation, visualization
└── README.md                      # Project documentation (this file)
```

---

## 👩‍💻 About

This project was completed as part of a Data Analysis course assignment.
It demonstrates real-world data cleaning and analysis skills using Python and Pandas.

**Skills demonstrated:** Data Cleaning · Feature Engineering · EDA · Data Visualization · Python · Pandas
love by INSHARAH SYED
