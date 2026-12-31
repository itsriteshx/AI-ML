# Day 32 — Binning (Discretization) & Binarization

- **Original PDF Notes:** [`Day_32_Binning_and_Binarization.pdf`](./Day_32_Binning_and_Binarization.pdf) (39 pages)
- **Notebooks:** [`day32.ipynb`](./day32.ipynb) *(Discretization / Binning)*, [`binarization.ipynb`](./binarization.ipynb) *(Binarization)*
- **Dataset:** [`train.csv`](./train.csv) (Titanic)

---

## 1. Binning / Discretization (`KBinsDiscretizer`)

Converts continuous numerical features into **discrete intervals (bins)** — helps handle **outliers** and **improve value spread** on skewed features.

### Strategies in `KBinsDiscretizer`
| Strategy | How Bins Are Created | Best For |
|---|---|---|
| **`'uniform'`** | Equal-width intervals | Spread-out data without extreme outliers |
| **`'quantile'`** | Equal number of observations per bin *(default)* | Skewed data & outliers |
| **`'kmeans'`** | 1D K-Means clustering centroids | Clustered / multimodal data |

### Implementation
```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import KBinsDiscretizer

kbin_age = KBinsDiscretizer(n_bins=15, encode='ordinal', strategy='quantile')
kbin_fare = KBinsDiscretizer(n_bins=15, encode='ordinal', strategy='quantile')

trf = ColumnTransformer([
    ('first', kbin_age, [0]),
    ('second', kbin_fare, [1]),
])

X_train_trf = trf.fit_transform(X_train)
X_test_trf = trf.transform(X_test)
```

- `encode='ordinal'` → integer bin IDs (`0, 1, 2, ...`)
- `encode='onehot'` → sparse one-hot matrix (`encode='onehot-dense'` for dense array)
- **Custom binning:** Use `pd.cut(series, bins=[...], labels=[...])` when you know domain thresholds!

---

## 2. Binarization (`Binarizer`)

Converts continuous values into **`0` or `1`** based on a single **threshold**:
- `value <= threshold → 0`
- `value > threshold → 1`

*Example (Titanic):* `family = SibSp + Parch` → `0` if traveling alone, `1` if traveling with family!

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import Binarizer

trf = ColumnTransformer([
    ('bin', Binarizer(copy=False), ['family']),  # default threshold=0.0
], remainder='passthrough')

X_train_trf = trf.fit_transform(X_train)
X_test_trf = trf.transform(X_test)
```
