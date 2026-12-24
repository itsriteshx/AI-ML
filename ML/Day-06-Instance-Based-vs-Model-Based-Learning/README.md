# Day 06 — Instance-Based vs Model-Based Learning

- **Original PDF Notes:** [`Day_06_Instance_Based_vs_Model_Based_Learning.pdf`](./Day_06_Instance_Based_vs_Model_Based_Learning.pdf) (8 pages)

---

## Overview

ML algorithms can be grouped by **how they learn from data**:

1. **Instance-Based Learning (*Memorize*)** — stores training examples and compares new points directly against them.
2. **Model-Based Learning (*Generalize*)** — learns a mathematical function/decision boundary from training data.

### Student Analogy

- **Instance-Based:** Like a student who memorizes solved examples and answers new questions by recalling the closest past example.
- **Model-Based:** Like a student who understands the underlying formula/concept and applies it to solve new problems.

---

## 1. Instance-Based Learning (Lazy Learning)

- **Core Concept:** No explicit model is built during training — the algorithm simply **memorizes all training points** and delays computation until prediction time (*"lazy learning"*).
- **How It Works:**
  1. **Training:** Store all training data points.
  2. **Prediction:** Calculate distance/similarity from the query point to stored examples → predict using the nearest neighbors (majority vote for classification, average for regression).
- **Classic Example — K-Nearest Neighbors (KNN):**
  - Features: `IQ`, `CGPA` → Target: `Placement (Yes/No)`
  - For a new student with `K = 3`, compute Euclidean distance, find 3 closest students, take majority vote (`2 Yes, 1 No → Predict Yes`).
- **Common Algorithms:** KNN, Radial Basis Function (RBF) Networks, Case-Based Reasoning.
- **Pros:** Zero training time, flexible for complex local patterns, non-parametric (no distribution assumptions).
- **Cons:** High storage (must retain all training data), slow prediction time, sensitive to outliers/noise.

---

## 2. Model-Based Learning

- **Core Concept:** Analyzes training data to learn a **compact mathematical model / decision boundary** and generalizes to unseen inputs.
- **How It Works:**
  1. **Training:** Learn parameters that capture global patterns / separate classes.
  2. **Prediction:** Apply the learned model directly — original training data can be discarded.
- **Common Algorithms:** Linear Regression, Logistic Regression, Decision Trees, Support Vector Machines (SVM), Neural Networks.
- **Pros:** Fast predictions, low storage (only stores parameters), generalizes well, often interpretable.
- **Cons:** Requires training time, may oversimplify if model assumptions don't fit data, less flexible for highly local quirks.

---

## Key Differences

| Aspect | Instance-Based | Model-Based |
|---|---|---|
| **Approach** | Memorizes examples | Learns patterns / parameters |
| **Training Phase** | Just stores data | Builds mathematical model |
| **Storage Required** | High (entire dataset) | Low (only parameters) |
| **Prediction Speed** | Slow (compares to all data) | Fast (applies formula) |
| **Generalization** | At prediction time | During training |
| **Training Data After Learning** | Must keep forever | Can discard |
| **Adaptability** | Naturally handles complex local patterns | Limited by model assumptions |
| **Interpretability** | Hard to interpret | Often interpretable |

---

## When to Use Which?

- **Instance-Based:** Small/evolving datasets, complex non-linear local patterns, low prediction volume, storage is not constrained.
- **Model-Based:** Large/static datasets, fast real-time predictions needed, limited storage/edge devices, interpretability matters.
