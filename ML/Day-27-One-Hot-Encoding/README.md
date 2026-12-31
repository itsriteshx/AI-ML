# Day 27 — One-Hot Encoding (Nominal Categorical Data)

- **Original PDF Notes:** [`Day_27_One_Hot_Encoding.pdf`](./Day_27_One_Hot_Encoding.pdf) (25 pages)
- **Notebook:** [`day27.ipynb`](./day27.ipynb)
- **Dataset:** [`cars.csv`](./cars.csv)

---

## Why One-Hot Encoding?

Most ML algorithms cannot accept strings, and assigning arbitrary numbers (`Red=0, Green=1, Blue=2`) falsely implies an ordering (`Blue > Green > Red`). **One-Hot Encoding** converts each category into its own binary `0/1` column.

---

## 1. Quick EDA — `pd.get_dummies()`

```python
import pandas as pd

df = pd.read_csv('cars.csv')

# Basic OHE
pd.get_dummies(df, columns=['fuel', 'owner'])

# Avoid the dummy variable trap (multicollinearity in linear models)
pd.get_dummies(df, columns=['fuel', 'owner'], drop_first=True)
```

> **Note:** `pd.get_dummies()` doesn't remember train categories for unseen test/production inputs — use **`OneHotEncoder`** from `sklearn` for real ML pipelines!

---

## 2. Production-Safe — `sklearn.preprocessing.OneHotEncoder`

```python
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder

X_train, X_test, y_train, y_test = train_test_split(
    df.iloc[:, 0:4], df.iloc[:, -1], test_size=0.2, random_state=2
)

ohe = OneHotEncoder(drop='first', sparse_output=False, dtype=np.int32)
X_train_new = ohe.fit_transform(X_train[['fuel', 'owner']])
X_test_new = ohe.transform(X_test[['fuel', 'owner']])

# Re-attach remaining numerical columns
X_train_final = np.hstack((X_train[['brand', 'km_driven']].values, X_train_new))
```

*(Note: `sparse=False` was renamed to **`sparse_output=False`** in scikit-learn 1.2+.)*

---

## 3. High-Cardinality Categories (Top Categories Trick)

For columns like `brand` with dozens of rare categories (which blow up column count):
```python
counts = df['brand'].value_counts()
threshold = 100
repl = counts[counts <= threshold].index

pd.get_dummies(df['brand'].replace(repl, 'uncommon'))
```
Group rare categories into **`'uncommon'`** (or use `min_frequency` / `max_categories` in modern `OneHotEncoder`!) before encoding.
