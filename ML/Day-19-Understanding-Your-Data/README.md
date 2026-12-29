# Day 19 — Understanding Your Data (Initial Data Exploration)

- **Original PDF Notes:** [`Day_19_Understanding_Your_Data.pdf`](./Day_19_Understanding_Your_Data.pdf) (33 pages)
- **Notebook:** [`day19.ipynb`](./day19.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic dataset)

---

## The 7 Essential Questions to Ask Any Dataset

Before cleaning, plotting, or modeling, always run these 7 quick checks:

| # | Question | Pandas Command | What It Reveals |
|---|---|---|---|
| **1** | **How big is the data?** | `df.shape` | `(rows, columns)` — dataset scale |
| **2** | **How does the data look?** | `df.head()` / `df.sample(5)` | Actual values, formatting, obvious weirdness (`sample(5)` avoids biased first rows) |
| **3** | **What are the column data types?** | `df.info()` | Dtypes (`int64`, `float64`, `object`), non-null counts, memory usage |
| **4** | **Are there any missing values?** | `df.isnull().sum()` | Null count per column (helps decide drop vs impute) |
| **5** | **How does it look mathematically?** | `df.describe()` | `count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max` for numerical columns |
| **6** | **Are there duplicate rows?** | `df.duplicated().sum()` | Exact duplicate count (`df.drop_duplicates()` to remove) |
| **7** | **How are columns correlated?** | `df.corr(numeric_only=True)['Survived']` | Linear correlation (`-1` to `+1`) with target / between features |

---

## Quick Template (Copy-Paste Starter)

```python
import pandas as pd

df = pd.read_csv('train.csv')

print("Shape:", df.shape)
display(df.sample(5))
df.info()
print("\nMissing values:\n", df.isnull().sum())
print("\nSummary stats:\n", df.describe())
print("\nDuplicates:", df.duplicated().sum())
print("\nCorrelation with Survived:\n", df.corr(numeric_only=True)['Survived'])
```

*(Note: In pandas 2.0+, pass `numeric_only=True` to `df.corr()` to avoid a `ValueError` on string columns like `Name` or `Sex`.)*

---

## Reading Key Signals Early

- **Memory optimization:** Look at `df.info()` — e.g., `float64 → float32`, `int64 → int16/int32`, low-cardinality strings → `category`.
- **Missing values:** Heavy missingness (e.g., `Cabin` ~77% null) may warrant dropping or creating a binary *"has_cabin"* feature; moderate missingness (e.g., `Age` ~20% null) → impute carefully.
- **Outliers in `df.describe()`:** Huge gap between `75%` and `max` (e.g., Titanic `Fare`) signals strong right-skew / outliers.
- **Correlation:** Measures **linear** relationship only — near-zero correlation doesn't guarantee zero non-linear signal!
