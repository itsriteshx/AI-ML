# Day 28 — ColumnTransformer in Scikit-Learn

- **Original PDF Notes:** [`Day_28_Column_Transformer.pdf`](./Day_28_Column_Transformer.pdf) (26 pages)
- **Notebook:** [`day28.ipynb`](./day28.ipynb)
- **Dataset:** [`covid_toy.csv`](./covid_toy.csv)

---

## Why `ColumnTransformer`?

Without `ColumnTransformer`, applying different preprocessing steps to different columns forces messy manual work:
1. Split columns manually
2. Fit/transform each encoder or imputer separately
3. Concatenate arrays back together with `np.concatenate()`

**`ColumnTransformer`** handles **all column-specific transforms in one clean, reusable step**!

---

## Syntax & Example (`covid_toy.csv`)

Columns:
- `fever` (numerical, has nulls) → **`SimpleImputer()`**
- `cough` (ordinal: `Mild < Strong`) → **`OrdinalEncoder()`**
- `gender`, `city` (nominal) → **`OneHotEncoder()`**
- `age` (already clean numerical) → **`remainder='passthrough'`**

```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder, OrdinalEncoder

df = pd.read_csv('covid_toy.csv')
X_train, X_test, y_train, y_test = train_test_split(
    df.drop(columns=['has_covid']), df['has_covid'], test_size=0.2, random_state=42
)

transformer = ColumnTransformer(
    transformers=[
        ('tnf1', SimpleImputer(), ['fever']),
        ('tnf2', OrdinalEncoder(categories=[['Mild', 'Strong']]), ['cough']),
        ('tnf3', OneHotEncoder(sparse_output=False, drop='first'), ['gender', 'city']),
    ],
    remainder='passthrough',  # Keep untouched columns ('age'); or 'drop' to discard
)

X_train_transformed = transformer.fit_transform(X_train)
X_test_transformed = transformer.transform(X_test)
```

---

## Key Parameters

- **`transformers`**: list of `(name, transformer, columns)` tuples
- **`remainder`**: `'drop'` (default — removes unlisted columns) or `'passthrough'` (keeps them as-is)
- Pairs seamlessly with **`Pipeline`** (Day 29)!
