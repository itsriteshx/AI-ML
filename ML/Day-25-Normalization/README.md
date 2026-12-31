# Day 25 — Feature Scaling: Normalization

- **Original PDF Notes:** [`Day_25_Normalization.pdf`](./Day_25_Normalization.pdf) (29 pages)
- **Notebook:** [`day25.ipynb`](./day25.ipynb)
- **Dataset:** [`wine_data.csv`](./wine_data.csv)

---

## Overview

Normalization rescales numeric features to a **common bounded range** without distorting relative order (crucial when units differ wildly — e.g., grams vs kg vs rupees).

---

## 4 Normalization Techniques

| Technique | Formula | Output Range | Best For |
|---|---|---|---|
| **MinMax Scaling** (`MinMaxScaler`) | $\dfrac{x - x_{\min}}{x_{\max} - x_{\min}}$ | **`[0, 1]`** | When exact bounds are known (e.g., pixels `0–255` → `0–1`, neural nets) |
| **Mean Normalization** | $\dfrac{x - x_{\text{mean}}}{x_{\max} - x_{\min}}$ | **`[-1, 1]`** (centered at 0) | When you want centered data *(not built-in in sklearn — write manually)* |
| **MaxAbs Scaling** (`MaxAbsScaler`) | $\dfrac{x}{|x_{\max}|}$ | **`[-1, 1]`** | **Sparse data** (preserves zeros!) |
| **Robust Scaling** (`RobustScaler`) | $\dfrac{x - \text{median}}{\text{IQR}}$ | Unbounded | **Datasets with heavy outliers** (uses median & IQR = `Q3 - Q1`) |

---

## Implementation

```python
from sklearn.preprocessing import MinMaxScaler, MaxAbsScaler, RobustScaler

scaler = MinMaxScaler()
scaler.fit(X_train)

X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

---

## Standardization vs Normalization — Quick Rule

- **Default choice in most ML workflows:** **Standardization (`StandardScaler`)**
- **Known min/max bounds (e.g., images):** **MinMaxScaler**
- **Heavy outliers present:** **RobustScaler**
- **Sparse matrix (lots of zeros):** **MaxAbsScaler**
- **Tree-based models:** Usually **no scaling needed**!
