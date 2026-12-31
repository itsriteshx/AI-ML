# Day 23 — Feature Engineering

- **Original PDF Notes:** [`Day_23_Feature_Engineering.pdf`](./Day_23_Feature_Engineering.pdf) (15 pages)

---

## What is Feature Engineering?

The process of using **domain knowledge and data transformations** to turn raw columns into informative features that help machine learning models learn better and generalize stronger.

---

## The 4 Pillars of Feature Engineering

1. **Feature Transformation**
   - Missing value imputation (mean/median/mode, KNN, iterative)
   - Handling categorical variables (Ordinal, Label, One-Hot Encoding)
   - Outlier detection & treatment (capping, trimming, IQR/Z-score)
   - Feature scaling (**Standardization**, **Normalization**)
   - Mathematical transforms (**Log**, **Box-Cox**, **Yeo-Johnson**, binning)
2. **Feature Construction**
   - Creating brand-new features manually from existing ones using domain insight.
   - *Example (Titanic):* `Family_Size = SibSp + Parch + 1`, then binning into `Alone / Small / Large`.
3. **Feature Selection**
   - Keeping only the most relevant columns and dropping redundant/noisy ones.
   - *Benefits:* Reduces overfitting, speeds up training, lowers complexity, saves compute/storage.
   - *Methods:* Filter, Wrapper, Embedded.
4. **Feature Extraction**
   - Combining existing features into new lower-dimensional representations (e.g., **PCA**, **LDA**, **t-SNE**, or combining `Length × Width → Area`).

---

## Quick Rule of Thumb

> Better **features** routinely beat a fancier **algorithm**. Master the 4 pillars (**Transform → Construct → Select → Extract**) before reaching for heavier models!
