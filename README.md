# Zomato Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Library-Matplotlib-11557c)
![Seaborn](https://img.shields.io/badge/Library-Seaborn-4c72b0)

Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python to uncover insights about restaurant types, customer votes, ratings, table booking, online ordering, and approximate cost for two people.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Tools & Libraries](#tools--libraries)
- [Dataset Overview](#dataset-overview)
- [Data Cleaning Steps](#data-cleaning-steps)
- [Exploratory Data Analysis & Key Findings](#exploratory-data-analysis--key-findings)
- [Key Insights & Conclusion](#key-insights--conclusion)
- [How to Run](#how-to-run)

---

## Project Overview

This project examines a dataset of **148 restaurant records** to answer key business and customer-behavior questions. Using **Pandas** for data cleaning and aggregation, and **Matplotlib / Seaborn** for visualization, the analysis highlights trends in customer preferences and restaurant performance.

### Objectives
- Inspect dataset structure, data types, and summary statistics.
- Clean and standardize the dataset (convert rating strings to floats, check for missing/duplicate values, standardize column names).
- Compare restaurant categories by record count, total votes, average rating, and estimated cost for two.
- Explore relationships between ratings, votes, and online-ordering availability.
- Provide actionable takeaways based on customer engagement patterns.

---

## Tools & Libraries

- **Python**
- **Jupyter Notebook**
- **Pandas** — Data loading, cleaning, and grouping
- **NumPy** — Numerical operations
- **Matplotlib** — Histograms, line plots, pie charts, and scatter plots
- **Seaborn** — Count plots, box plots, and heatmaps

### Installation
```bash
pip install pandas numpy matplotlib seaborn
```

---

## Dataset Overview

- **File:** `zomato_data.csv` (or `zomato_data(1).csv`)
- **Shape:** 148 rows × 7 columns
- **Data Quality:** 0 missing values, 0 fully duplicated rows

| Column Name | Data Type (Cleaned) | Description |
| :--- | :--- | :--- |
| `name` / `restaurant name` | `str` | Name of the restaurant |
| `online_order` | `str` | Whether online ordering is available (`Yes` / `No`) |
| `book_table` | `str` | Whether table booking is available (`Yes` / `No`) |
| `rate` | `float64` | Rating converted from `x/5` text format to numeric |
| `votes` | `int64` | Total number of customer votes |
| `approx_cost(for two people)` | `int64` | Approximate cost for two people (in ₹) |
| `listed_in(type)` | `str` | Category of the restaurant (`Buffet`, `Cafes`, `Dining`, `other`) |

---

## Data Cleaning Steps

1. **Rating Conversion:** Extracted the numeric value before `/` from the `rate` column (e.g., `4.1/5` → `4.1`) and converted it to `float64`:
   ```python
   def handleRate(value):
       value = str(value).split('/')
       value = value[0]
       return float(value)

   dataframe['rate'] = dataframe['rate'].apply(handleRate)
   ```
2. **Column Standardization:** Converted column names to lowercase and optionally shortened `approx_cost(for two people)` to `approx_cost`.
3. **Quality Check:** Verified `df.isnull().sum()` (all 0) and `df.duplicated().sum()` (0 duplicate rows).

---

## Exploratory Data Analysis & Key Findings

### 1. Restaurant Type Distribution (`countplot`)
- **Dining** dominates the dataset with **110 of 148 records (74.3%)**.
- Followed by **Cafes**, **other**, and **Buffet**.

### 2. Total Votes by Restaurant Type (`groupby` + Line Plot)
- **Dining:** 20,363 votes
- **other:** 9,367 votes
- **Cafes:** 6,434 votes
- **Buffet:** 3,028 votes

### 3. Table Booking Availability (`value_counts` + Pie Chart)
- **No:** 140 restaurants (**94.6%**)
- **Yes:** 8 restaurants (**5.4%**)

### 4. Top 5 Restaurants by Votes (`nlargest` + Horizontal Bar Chart)
- **Empire Restaurant:** 4,884 votes
- **Meghana Foods:** 4,401 votes
- **Onesta:** 2,556 votes *(appears twice in the dataset)*
- **Kabab Magic:** 1,720 votes

### 5. Ratings vs. Votes (`scatter`)
- Shows a **moderate positive correlation (r ≈ 0.49)** between ratings and customer votes *(correlation does not imply causation)*.

### 6. Average Rating by Restaurant Type (`groupby` mean)
- **other:** 3.91 / 5
- **Buffet:** 3.84 / 5
- **Cafes:** 3.77 / 5
- **Dining:** 3.57 / 5

### 7. Overall Rating Distribution (`hist`)
- **Range:** 2.6 to 4.6
- **Mean:** 3.63 | **Median:** 3.7 | **Mode:** 3.8
- Most restaurants received ratings between **3.5 and 4.0**.

### 8. Cost for Two Analysis (`countplot` & `groupby` mean)
- **Most common cost (couples' preference):** **₹300**
- **Average cost by type:**
  - **Buffet:** ₹671.43
  - **other:** ₹668.75
  - **Cafes:** ₹545.65
  - **Dining:** ₹357.27

### 9. Online Ordering vs. Ratings (`boxplot`)
- Restaurants **with** online ordering: **3.86 average** (median 3.9)
- Restaurants **without** online ordering: **3.49 average** (median 3.4)

### 10. Restaurant Type vs. Online Ordering (`pivot_table` + Heatmap)

| Restaurant Type | No Online Order | Yes Online Order |
| :--- | :---: | :---: |
| **Dining** | 77 | 33 |
| **Cafes** | 8 | 15 |
| **Buffet** | 3 | 4 |
| **other** | 2 | 6 |

- **Dining** restaurants primarily operate offline, whereas **Cafes** receive more online orders.

---

## Key Insights & Conclusion

- **Dining** is the largest category (74.3% of records) and generates the highest total customer votes (20,363), making it a prime target for **offline dining offers and promotions**.
- **Cafes** lean heavily toward **online ordering**, and restaurants offering online ordering generally maintain higher average ratings (**3.86 vs. 3.49**).
- **Buffet** restaurants carry the highest average cost for two (**₹671.43**), while **₹300** is the most frequent price point overall.
- **Table booking** is rare in this sample (only **5.4%** of restaurants).
- *Note:* These findings describe the 148 supplied records and should not be generalized to all Zomato restaurants.

---

## How to Run

1. Clone this repository and ensure `zomato_data.csv` is in the same directory as the notebook.
2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Run all cells sequentially to reproduce the data cleaning steps, summary tables, and visualizations.
