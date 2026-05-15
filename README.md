# 📚 Book Bazaar — Data Cleaning & Market Insights

> **End-to-end data analysis project:** transforming a messy, post-migration dataset into actionable business intelligence for an online book marketplace.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white&style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white&style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white&style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white&style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Structure](#-project-structure)
- [Analysis Breakdown](#-analysis-breakdown)
- [Key Takeaways](#-key-takeaways)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Author](#-author)

---

## 🧩 Project Overview

**Book Bazaar** is an online marketplace for books that recently migrated its data across two systems — book metadata and user engagement. As the lead Data Analyst, I was responsible for designing and executing a full data quality pipeline before any insights could be drawn.

This project covers a production-realistic workflow:

| Stage | Focus |
|-------|-------|
| 🧹 Data Cleaning | Deduplication, missing value treatment |
| 🚨 Outlier Detection | IQR-based statistical flagging |
| 📅 Feature Engineering | Datetime parsing & extraction |
| 📊 Business Intelligence | Author, publisher & rating trend analysis |

---

## 📁 Project Structure

```
book-bazaar-analysis/
│
├── data/
│   ├── books_raw.csv                  # Original dataset (pre-cleaning)
│   └── books_cleaned.csv              # Final analysis-ready dataset
│
├── notebooks/
│   └── book_bazaar_analysis.ipynb     # End-to-end analysis notebook
│
├── outputs/
│   ├── outlier_flagged.csv            # Books flagged by IQR method
│   └── top_authors_ratings.csv        # Author-level aggregation results
│
└── README.md
```

---

## 🔍 Analysis Breakdown

### 🧹 Phase 1 — Data Cleaning

Real-world data is never clean. This phase built a systematic pipeline to handle every quality issue found in the dataset.

| Task | Method |
|------|--------|
| Detect exact duplicate rows | `df.duplicated()` |
| Remove duplicate rows | `df.drop_duplicates()` |
| Deduplicate by title + author | `groupby` → keep row with highest `average_rating` |
| Fill missing `publisher` | Static fill: `"Unknown Publisher"` |
| Fill missing `language_code` | Mode imputation (most frequent value) |
| Impute missing `num_pages` | Median imputation (robust to skew) |

---

### 🚨 Phase 2 — Outlier Detection

Applied the **IQR (Interquartile Range)** method — more robust than z-score for skewed distributions — to flag anomalous `ratings_count` values without discarding them outright.

```python
Q1 = df['ratings_count'].quantile(0.25)
Q3 = df['ratings_count'].quantile(0.75)
IQR = Q3 - Q1

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

df['is_outlier_rating'] = (
    (df['ratings_count'] > upper_bound) |
    (df['ratings_count'] < lower_bound)
)
```

> A new boolean column `is_outlier_rating` was created (`True` / `False`) for transparent, auditable downstream review — rather than silently dropping data.

---

### 📅 Phase 3 — Feature Engineering

Extracted time-based signals from raw date strings to enable temporal analysis.

- ✅ Converted `publication_date` → `datetime` (handling format inconsistencies)
- ✅ Extracted `publication_year` as a standalone integer column
- ✅ Filtered books published **before 1950** for historical catalog analysis
- ✅ Identified the **most common publication year** across the full catalog

---

### 📊 Phase 4 — Business Insights

#### ✍️ Author Analysis
- Author with the **most** books in the catalog
- Author with the **fewest** books (long-tail detection)
- **Average rating** and **total rating count** aggregated by author

#### 🏢 Publisher Analysis
- **Top 5 publishers** by total number of books listed

#### 📉 Sharpest Rating Drop *(Flagship Insight)*

> *Which book caused the steepest decline in an author's average reception — and when?*

This insight has direct editorial implications: it can surface authors whose later works underperformed, informing acquisition and curation decisions.

**Approach:**

1. Sort all books by `authors` → `publication_year`
2. Use `shift(1)` to retrieve each book's predecessor rating within the same author group
3. Compute `rating_drop = prev_avg_rating − current_avg_rating`
4. Surface the record with the maximum drop

```python
df_sorted = df.sort_values(['authors', 'publication_year'])

df_sorted['prev_rating'] = (
    df_sorted.groupby('authors')['average_rating'].shift(1)
)

df_sorted['rating_drop'] = (
    df_sorted['prev_rating'] - df_sorted['average_rating']
)

sharpest_drop_book = df_sorted.loc[df_sorted['rating_drop'].idxmax()]
print(sharpest_drop_book[['title', 'authors', 'publication_year', 'average_rating', 'rating_drop']])
```

---

## 💡 Key Takeaways

- **Systematic cleaning first** — no analysis is valid on a dataset that hasn't been audited for duplicates and nulls
- **IQR > hardcoded thresholds** for skewed distributions like `ratings_count`; it adapts to the data's own spread
- **Flag, don't drop** — preserving outliers with a boolean column maintains data integrity while enabling selective filtering
- **Temporal feature extraction** unlocks trend analysis that flat text dates cannot support
- **The sharpest-drop metric** is more actionable than average ratings alone — it identifies inflection points in an author's reception arc

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.10+ | Core language |
| Pandas | 2.x | Data manipulation & cleaning |
| NumPy | 1.x | Numerical ops, IQR calculation |
| Matplotlib | 3.x | Visualizations |
| Seaborn | 0.x | Statistical plotting |
| Jupyter Notebook | — | Interactive analysis environment |

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/shuklasatyam9568-coder/book-bazaar-analysis.git
cd book-bazaar-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook notebooks/book_bazaar_analysis.ipynb
```

---

## 👤 Author

**Satyam Shukla**
Data Analyst | Python · Pandas · SQL · EDA

📧 [shuklasatyam9568@gmail.com](mailto:shuklasatyam9568@gmail.com)
🔗 [LinkedIn](https://www.linkedin.com/in/satyam-shukla-92615928a)
🐙 [GitHub](https://github.com/shuklasatyam9568-coder)

---

<p align="center">
  <em>"Data is the new oil — but only if you refine it."</em>
</p>
