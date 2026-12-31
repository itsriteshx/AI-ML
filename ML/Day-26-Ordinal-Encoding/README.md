# Day 26 — Ordinal Encoding & Label Encoding

- **Original PDF Notes:** [`Day_26_Ordinal_Encoding.pdf`](./Day_26_Ordinal_Encoding.pdf) (21 pages)
- **Notebook:** [`day26.ipynb`](./day26.ipynb)
- **Dataset:** [`customer.csv`](./customer.csv)

---

## Types of Categorical Data

- **Nominal:** Categories have **no natural order** (e.g., `City`, `Color`, `Gender`) → use **One-Hot Encoding** (Day 27).
- **Ordinal:** Categories have a **clear meaningful order** (e.g., `Poor < Average < Good`, `School < UG < PG`) → use **Ordinal Encoding**.

---

## 1. `OrdinalEncoder` (for Input Features `X`)

Always pass the explicit category order — otherwise sklearn assigns integers alphabetically!

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OrdinalEncoder

df = pd.read_csv('customer.csv').iloc[:, 2:]
X_train, X_test, y_train, y_test = train_test_split(
    df.iloc[:, 0:2], df.iloc[:, -1], test_size=0.2, random_state=0
)

oe = OrdinalEncoder(categories=[
    ['Poor', 'Average', 'Good'],  # review column order
    ['School', 'UG', 'PG'],       # education column order
])
oe.fit(X_train)

X_train = oe.transform(X_train)
X_test = oe.transform(X_test)
print(oe.categories_)
```

---

## 2. `LabelEncoder` (ONLY for Target Column `y`)

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()
le.fit(y_train)

y_train = le.transform(y_train)
y_test = le.transform(y_test)
```

---

## Key Rules

- Use **`OrdinalEncoder`** on **ordinal input columns (`X`)** and specify `categories=[...]` explicitly.
- Use **`LabelEncoder`** **strictly on the target (`y`)** (1D array), never on input features.
- Always follow **`fit` on train → `transform` train & test** to prevent data leakage.
