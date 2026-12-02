# 🛒 Customer Transaction Data Preprocessing and Feature Engineering

👤 **Author:** Rami Ashutosh

A complete data preprocessing pipeline built in a single Jupyter notebook 📓. It merges customer, transaction and product data from three different file formats, cleans it, and turns it into a feature-rich dataset that is ready for analysis or machine learning 🤖.

---

## 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🔄 Pipeline at a Glance](#-pipeline-at-a-glance)
- [🗂️ Datasets](#️-datasets)
- [📁 Project Structure](#-project-structure)
- [🛠️ Techniques Covered](#️-techniques-covered)
- [✨ Engineered Features](#-engineered-features)
- [🔍 Key Findings](#-key-findings)
- [⚙️ Installation](#️-installation)
- [▶️ How to Run](#️-how-to-run)
- [📤 Output](#-output)
- [⚠️ Limitations and Notes](#️-limitations-and-notes)
- [👤 Author](#-author)

---

## 📌 Project Overview

Real projects rarely start with one clean table. Here the data comes as a **CSV** 📄 (customers), a **JSON** file 🧾 (transactions) and a **SQL script** 🗄️ (products). The notebook loads all three, joins them into one table of 1000 transactions, and then works through the usual preprocessing steps: EDA, missing data, outliers, date/time features, encoding, scaling and feature construction.

## 🔄 Pipeline at a Glance

```
customers.csv ----\
transactions.json --+--> Merge --> EDA --> Missing Data --> Outliers
products.sql ------/                                            |
                                                                v
 Final CSV  <-- Feature Construction <-- Scaling <-- Encoding <-- Date/Time Features
```

## 🗂️ Datasets

| 📦 File | 🧩 Format | 🏷️ Columns |
|---|---|---|
| `customers_1000.csv` | CSV | customer_id, name, age, gender, city, income |
| `transactions_1000.json` | JSON | transaction_id, customer_id, product_id, amount, payment_mode, date |
| `products_1000.sql` | SQL script | product_id, product_name, category, price, stock |

The SQL script is executed in an in-memory SQLite database, and the products table is read into pandas with a `SELECT` query.

After merging (inner joins on `customer_id` and then `product_id`) the table has **1000 rows and 15 columns** ✅.

## 📁 Project Structure

```
.
├── DEPF_EXAM_.ipynb                          # main notebook
├── customers_1000.csv                        # input
├── transactions_1000.json                    # input
├── products_1000.sql                         # input
├── Final_Customer_Transaction_Analysis.csv   # output
└── README.md
```

## 🛠️ Techniques Covered

| 🔹 Stage | 📝 What is done |
|---|---|
| 📊 Exploratory Data Analysis | Histograms, skewness, scatter plot, city-wise averages, pair plot |
| 🧹 Missing Data | Median and mode fill, `SimpleImputer`, missing flags, `KNNImputer`, `IterativeImputer` (MICE), `dropna` |
| 🚨 Outliers | Z-score, IQR rule, percentile method, winsorizing (clipping), box plot |
| 📅 Date/Time | Year, month, day, day name, hour, weekday, weekend flag |
| 🔢 Encoding | Label encoding, one-hot encoding, ordinal encoding, binning |
| 📏 Scaling | `StandardScaler`, `MinMaxScaler`, `MaxAbsScaler`, `RobustScaler`, `Normalizer`, `ColumnTransformer` |
| 🔁 Transformations | Log, square root, reciprocal, Box-Cox, Yeo-Johnson |

## ✨ Engineered Features

| 🆕 Feature | 💡 Meaning |
|---|---|
| `income_winsorized` | Income clipped between the 1st and 99th percentile |
| `is_weekend` | 1 if the purchase was on Saturday or Sunday |
| `customer_number`, `product_number` | Numeric part of the customer and product IDs |
| `gender_encoded` | Female = 0, Male = 1 |
| `income_group` | Low / Medium / High / Very High using fixed income limits |
| `income_equal_width`, `income_quantile` | Equal-width bins and quartile bins of income |
| `total_purchases` | Number of transactions per customer |
| `days_active` | Days between first and last purchase (minimum 1) |
| `purchase_per_day` | `total_purchases` divided by `days_active` |
| `amount_log`, `amount_sqrt`, `amount_reciprocal` | Transforms of transaction amount |
| `price_boxcox` | Box-Cox transform of price |
| `income_yeojohnson` | Yeo-Johnson transform of income |
| `frequent_buyer` | 1 if the customer has more than 2 purchases |

## 🔍 Key Findings

- ✅ The merged data has **no missing values**.
- 📈 **Age and income are almost symmetric** (skewness close to 0), while **amount (about 4.5) and price (about 3.9) are strongly right-skewed**. This is why log and Box-Cox transforms are used.
- 🚨 Z-score and IQR methods find **no income outliers**. The percentile method flags a few rows at the lowest and highest ends, so income is winsorized instead of dropped.
- 🏙️ Average income, transaction amount and product price **differ clearly from city to city**.

## ⚙️ Installation

Python 3 🐍 is required, along with these libraries:

```
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

`sqlite3` and `warnings` are part of the Python standard library.

## ▶️ How to Run

1. 📥 Clone or download the project and keep the three data files in one folder.
2. 🚀 Start Jupyter:
   ```
   jupyter notebook
   ```
3. 📓 Open `DEPF_EXAM_.ipynb`.
4. ✏️ In the **Load All Datasets** section, replace the Windows file paths (`C:\Users\Admin\Downloads\...`) with the paths to your own files.
5. ⏯️ Run all cells from top to bottom (**Kernel > Restart & Run All**).

## 📤 Output

`Final_Customer_Transaction_Analysis.csv` 💾 is created in the working folder. It contains 1000 rows and about 38 columns: the original 15 merged columns plus all the engineered features listed above.

## ⚠️ Limitations and Notes

- 🔁 Data is at **transaction level**, so customer-level features such as `total_purchases` repeat on every row of the same customer.
- 🧪 Imputers and scalers are fitted on the **whole dataset**. For model building, fit them on the training split only to avoid data leakage.
- 🎓 The ordinal encoding step uses a small example (education levels) because the dataset has no education column.
- ➕ Box-Cox needs strictly positive values, which is true for `price` here.

## 👤 Author

**Rami Ashutosh**
