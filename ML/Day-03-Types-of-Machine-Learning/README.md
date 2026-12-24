# Day 03 — Types of Machine Learning

- **Original PDF Notes:** [`Day_03_Types_of_Machine_Learning.pdf`](./Day_03_Types_of_Machine_Learning.pdf) (16 pages)

---

## Overview

Based on **supervision / label availability**, Machine Learning is divided into 4 main types:

1. **Supervised Learning** — fully labeled data `(X, Y)`
2. **Unsupervised Learning** — unlabeled data `(X only)`
3. **Semi-Supervised Learning** — small labeled set + large unlabeled set
4. **Reinforcement Learning** — interaction with an environment using rewards and penalties

---

## 1. Supervised Learning

- **Definition:** Learns a mapping from input features `X` to known output labels `Y` using labeled training data.
- **Two Subtypes:**
  - **Regression** — predicts **continuous/numerical** values.
    - *Examples:* House price (`$450,000`), salary package (`₹8.9 LPA`), rainfall (`125 mm`).
  - **Classification** — predicts **categorical/discrete** labels.
    - *Examples:* Student placement (`Yes`/`No` from `IQ` and `CGPA`), spam detection (`Spam`/`Not Spam`), dog vs cat, disease type.

---

## 2. Unsupervised Learning

- **Definition:** Works with unlabeled data (`X` only) to discover hidden patterns, groupings, or structure.
- **Four Subtypes:**
  1. **Clustering** — groups similar data points (e.g., student segments: *Top Performers*, *Underachievers*, *Hard Workers*; customer segmentation).
  2. **Dimensionality Reduction** — reduces feature count while preserving key information (e.g., **PCA**; reducing 784-pixel MNIST digits to 2D/3D).
  3. **Anomaly Detection** — identifies rare outliers deviating from normal behavior (e.g., credit card fraud `$5000` vs normal `$20–$100`, network intrusion, manufacturing defects).
  4. **Association Rule Learning** — discovers co-occurrence rules in large transactional datasets (e.g., Walmart case study: `{Baby Diapers} → {Beer}`).

---

## 3. Semi-Supervised Learning

- **Definition:** Combines a **small labeled dataset** with a **large unlabeled dataset**.
- **Why Use It:** Labeling is expensive, slow, and often requires domain experts.
- **How It Works:**
  1. Start with a small labeled set and train an initial model.
  2. Predict labels on unlabeled data.
  3. Add confident predictions to the training set.
  4. Retrain iteratively until convergence.
- **Real-World Example — Google Photos:** Automatically clusters similar faces (unsupervised); user labels **one** photo as *"Dad"* and the system propagates that label to hundreds of matching photos.
- **Trade-offs:** Greatly reduces labeling cost and leverages abundant unlabeled data, but initial errors can propagate if not validated carefully.

---

## 4. Reinforcement Learning

- **Definition:** An agent learns optimal behavior by interacting with an environment and maximizing **cumulative reward**.
- **Core Components (Self-Driving Car example):**
  - **Agent:** Learner/decision maker (car's AI system)
  - **Environment:** World it interacts with (road, traffic, weather)
  - **State:** Current situation (position, speed, nearby objects)
  - **Action:** Available choices (accelerate, brake, turn)
  - **Reward:** Feedback signal (`+10` safe driving, `-100` crash)
  - **Policy:** Strategy mapping states to actions
- **Learning Loop:** `Observe → Decide (via Policy) → Act → Receive Reward/Penalty → Update Policy`
- **Famous Example:** **AlphaGo** (DeepMind) used Deep Reinforcement Learning to beat the world Go champion (4–1).
- **Applications:** Gaming, robotics, autonomous vehicles, resource management, finance/trading.

---

## Comparison Table

| Type | Data Needed | Feedback | Goal | Difficulty | Typical Share | Examples |
|---|---|---|---|---|---|---|
| **Supervised** | Labeled `(X, Y)` | Immediate | Predict `Y` from `X` | Medium | ~70% | Spam filter, price prediction |
| **Unsupervised** | Unlabeled `(X)` | None | Discover structure | Medium–Hard | ~20% | Customer segmentation, anomaly detection |
| **Semi-Supervised** | Small labeled + large unlabeled | Partial | Reduce labeling effort | Medium | ~5% | Google Photos face grouping |
| **Reinforcement** | Environment interaction | Delayed rewards | Maximize cumulative reward | Hard | ~5% | AlphaGo, robotics, self-driving |

---

## Quick Decision Framework

- **Have complete labels?** → Supervised Learning (`Continuous → Regression`, `Categorical → Classification`)
- **Have partial labels?** → Semi-Supervised Learning
- **No labels, need patterns?** → Unsupervised Learning (Clustering, Dimensionality Reduction, Anomaly Detection, Association Rules)
- **Need to act in an environment for rewards?** → Reinforcement Learning
