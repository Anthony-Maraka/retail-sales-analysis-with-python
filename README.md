# Kakuma Fresh Mart Sales Analysis

**From messy point-of-sale records to clear revenue insights, using Python and pandas**

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Findings](#findings)
6. [Recommendations](#recommendations)
7. [Limitations](#limitations)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Project Structure](#project-structure)
10. [How to Run](#how-to-run)

---

## Executive Summary

Kakuma Fresh Mart is a retail business with three branches: **Kakuma Town, Lodwar and Kitale**. This project takes three weeks of raw sales records (1 to 21 October 2026), cleans them, and answers four questions about where revenue comes from, what drives it, how customers behave and when sales peak.

The raw file contained duplicates, inconsistent labels, mixed date formats, text prices and missing values. After cleaning, **2,467 records** were ready for analysis, and **KES 949,214** in revenue was analysed across **2,464 sales lines**.

**Key results**

| # | Finding |
|---|---------|
| 1 | **Kakuma Town earns about 40% of revenue because it makes more sales, not because customers spend more.** It records 1,000 sales lines against roughly 730 at each other branch, and its average per line (KES 376) is the lowest of the three. |
| 2 | **Revenue is concentrated.** Grains, Cooking and Dairy bring 72% of revenue, and 5 of 19 products bring 54%. |
| 3 | **The best earners are not the best sellers by units.** Eggs are the top earner (15% of revenue) but rank 10th by units sold. Water leads on units. |
| 4 | **Returning customers do not spend more per line** than new ones (KES 386 vs KES 384). |
| 5 | **Weekends earn about 41% more per day than weekdays** (KES 57,141 vs KES 40,425), and the lift appears in every branch. |

**Recommended action:** schedule more staff and make sure stock is full for Saturday and Sunday.

---

## Business Problem

Management of a multi-branch retail business needs to understand what is driving sales before making decisions about staffing and stock. The raw sales file could not be used for this directly because it was inconsistent and incomplete.

This project answers four business questions:

1. **Where does revenue come from?** Which branches bring in more revenue, and is it because customers spend more or because there are more of them?
2. **What drives revenue?** Which categories and products contribute the largest share?
3. **Do customers behave differently?** Do returning customers spend differently from other shoppers, and how do customers pay?
4. **When do we sell the most?** Which days are strongest, and is the pattern the same in every branch?

---

## Dataset

| Item | Detail |
|------|--------|
| Source file | `kakuma_fresh_mart_sales.csv` (raw) |
| Period | 1 to 21 October 2026 (three weeks) |
| Raw size | 2,509 rows, 9 columns |
| Clean size | 2,467 rows, 13 columns |
| Branches | Kakuma Town, Lodwar, Kitale |
| Products | 19 products in 6 categories (Cooking, Drinks, Grains, Dairy, Produce, Household) |

**Columns:** `receipt`, `date`, `branch`, `product`, `category`, `qty`, `price`, `payment`, `customer`

Each row is one sales line. The cleaning step adds four flag columns: `imputed_price`, `is_return`, `unusual_qty` and `new_customer`.

---

## Methodology

The work follows three stages, each in its own notebook.

### 1. Explore the raw data (`Exploring_data_with_pandas.ipynb`)

Before changing anything, I profiled the data with `shape`, `info()`, `describe()`, `isna()`, `duplicated()`, `nunique()` and `value_counts()`. This surfaced the problems below.

### 2. Clean the data (`Data_cleaning_with_pandas.ipynb`)

Cleaning was done on a copy so the raw data stayed untouched.

| Issue found | Evidence | Action taken |
|-------------|----------|--------------|
| Duplicate rows | 30 exact duplicates (2,509 to 2,479 rows) | Dropped; receipt IDs then confirmed unique |
| Inconsistent branch names | 9 spellings of 3 branches (e.g. `LODWAR`, `kitale`) | Trimmed and standardised to title case |
| Inconsistent category labels | 18 spellings of 6 categories | Trimmed and standardised to title case |
| Inconsistent payment labels | `mpesa`, `Mpesa`, `M-PESA` for M-Pesa; 61 missing | Mapped to one `M-Pesa` label; missing set to `Unknown` |
| Mixed date formats | ISO (`2026-10-01`) and day/month/year (`01/10/2026`) | Parsed each format explicitly, combined into one datetime column |
| Missing quantity | 12 rows | Dropped, since revenue cannot be calculated without it |
| Price stored as text, with invalid values | Text column; `TBC` entries; zero prices; blanks | Converted to numeric; invalid values set to missing |
| Missing or invalid prices | 50 values after conversion | Filled with the **median price of the same product** and marked in `imputed_price` |
| Suspicious quantities | A single 999-unit order; negative quantities | Flagged (`unusual_qty` for more than 100 units, `is_return` for negative), not deleted |
| Missing customer IDs | 1,394 in the raw data | Flagged in `new_customer` |

The cleaned file was saved as `kakuma_fresh_mart_sales_clean.csv` and reloaded to confirm it saved correctly.

### 3. Analyse the data (`Data_Analysis_with_pandas.ipynb`)

- Created a `revenue` column (`qty` x `price`).
- Excluded lines flagged as unusual quantity so one extreme order could not distort totals.
- Answered each business question with `groupby`, `agg`, `pivot_table` and `crosstab`.
- Measured share of revenue instead of raw amounts when comparing categories and products.
- Calculated **per-day** averages when comparing weekends with weekdays, because there are fewer weekend days.
- Tested whether each finding held across **every branch**, not just overall.

---

## Findings

**Headline numbers:** KES **949,214** revenue | **2,464** sales lines | about **KES 385** per sales line | **19** products | **3** branches

### 1. Kakuma Town leads on volume, not on spend per sale

| Branch | Revenue (KES) | Share | Sales lines | Average per line (KES) |
|--------|--------------:|------:|------------:|-----------------------:|
| Kakuma Town | 375,795 | 39.6% | 1,000 | 376 |
| Lodwar | 287,493 | 30.3% | 727 | 395 |
| Kitale | 285,926 | 30.1% | 737 | 388 |

Lodwar and Kitale are **not weaker per customer**; their average sale is higher than Kakuma Town's.

### 2. Revenue is concentrated in a few categories and products

| Category | Share of revenue |
|----------|-----------------:|
| Grains | 25.2% |
| Cooking | 24.5% |
| Dairy | 22.6% |
| Household | 10.9% |
| Drinks | 10.3% |

| Top 5 products by revenue | Share |
|---------------------------|------:|
| Eggs | 15.0% |
| Cooking oil | 13.4% |
| Rice | 9.9% |
| Wheat flour | 8.5% |
| Detergent | 7.7% |

### 3. Revenue and volume tell different stories

| Top 5 products by units sold | Units |
|------------------------------|------:|
| Water | 552 |
| Soda | 505 |
| Milk | 500 |
| Wheat flour | 425 |
| Sugar | 413 |

Eggs earn the most revenue but rank **10th by units sold** (298 units), while Water leads on units.

### 4. Returning customers spend the same as new ones

| Customer type | Sales lines | Average per line (KES) | Median per line (KES) |
|---------------|------------:|-----------------------:|----------------------:|
| Returning | 1,097 | 386 | 250 |
| New | 1,367 | 384 | 260 |

There is no sign that returning customers spend more per line.

### 5. Payment habits are similar across branches

| Payment method | Share of sales lines |
|----------------|---------------------:|
| Cash | 44.6% |
| M-Pesa | 42.7% |
| Card | 6.9% |
| Credit | 3.3% |
| Unknown | 2.5% |

Cash (42 to 46%) and M-Pesa (40 to 45%) lead in all three branches.

### 6. Weekends are the peak, in every branch

| Day | Average daily revenue (KES) |
|-----|----------------------------:|
| Monday | 43,471 |
| Tuesday | 43,789 |
| Wednesday | 39,637 |
| Thursday | 35,974 |
| Friday | 39,253 |
| **Saturday** | **56,029** |
| **Sunday** | **58,252** |

Weekend days earn about **41% more** than weekdays (KES 57,141 vs KES 40,425 per day).

| Branch | Weekday (KES/day) | Weekend (KES/day) | Weekend lift |
|--------|------------------:|------------------:|-------------:|
| Kakuma Town | 16,147 | 22,264 | +38% |
| Kitale | 12,152 | 17,274 | +42% |
| Lodwar | 12,125 | 17,602 | +45% |

---

## Recommendations

1. **Schedule more staff for Saturday and Sunday**, when daily revenue is about 41% higher.
2. **Make sure stock is full before the weekend** so the busiest days are not lost to stock-outs.
3. **Confirm day-level patterns with a longer sales window** before making decisions about individual weekdays (see Limitations).

---

## Limitations

- **Short period.** The data covers three weeks, so each weekday appears only three times. The weekend vs weekday pattern is consistent across branches, but differences between individual weekdays are weak evidence.
- **Revenue, not profit.** The dataset has no cost data, so findings describe sales, not margin.
- **Returning customers** are identified by the presence of a customer ID, so shoppers with no ID recorded are counted as new.
- **Returns and imputed prices are kept.** Negative quantities and median-filled prices are flagged but remain in revenue totals.
- **Extreme order excluded.** Lines with an unusual quantity (more than 100 units) were left out of the analysis.

---

## Skills Demonstrated

| Area | What this project shows |
|------|-------------------------|
| **Data profiling** | `info`, `describe`, `isna`, `duplicated`, `nunique`, `value_counts` to find quality issues before cleaning |
| **Data cleaning** | De-duplication, label standardisation, date parsing across mixed formats, type conversion, handling missing and invalid values |
| **Imputation and flagging** | Median imputation by product; flag columns that keep an audit trail instead of silently deleting records |
| **Feature engineering** | Revenue, weekday and weekend indicators, new vs returning customer indicator |
| **Data analysis** | `groupby`, `agg`, `pivot_table`, `crosstab`, share-of-total and per-day normalisation |
| **Business thinking** | Turning a business question into a calculation and each result into a "so what" |
| **Communication** | Plain-language findings, stated caveats, and actions for decision makers |
| **Tools** | Python, pandas, Jupyter Notebook, Git and GitHub |

-----------------------------------------
**Author:** Anthony Maraka | Data Analyst
-----------------------------------------
