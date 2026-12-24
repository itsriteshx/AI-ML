# Day 04 — Batch Machine Learning (Offline vs Online)

- **Original PDF Notes:** [`Day_04_Batch_Machine_Learning.pdf`](./Day_04_Batch_Machine_Learning.pdf) (8 pages)

---

## Overview

ML can also be classified by **how models are trained in production**:

- **Batch Learning (Offline Learning)** — train once on the entire dataset, then deploy as a static model.
- **Online Learning (Incremental Learning)** — continuously update the model on incoming data streams.

### Development vs Production Environment

- **Development Environment:** Local machines / notebooks where models are built, trained, and validated.
- **Production Environment:** Live servers where trained models serve real users and process live traffic.

---

## Batch Learning (Offline Learning)

- **Definition:** The model is trained offline on the **complete dataset** at once, then deployed to production as a **static (fixed)** model. To incorporate new data, the model must be **retrained from scratch**.
- **Workflow:**
  1. Collect complete training dataset
  2. Train model offline on full dataset
  3. Validate and test performance
  4. Deploy to production server
  5. Serve predictions to users

### Example — Movie Recommendation System

- Trained in January on 10,000 movies.
- By June, 2,000 new blockbusters have been released — the static batch model **knows nothing about them** until fully retrained.

---

## Problems & Disadvantages of Batch Learning

1. **Static Model / Staleness:** Cannot learn from new data after deployment; becomes outdated as trends change.
2. **Large Data Handling:** Massive growing datasets can exceed RAM/system limits during full retraining.
3. **Hardware Limitations:** Requires heavy compute (cloud/distributed systems) to retrain on all data.
4. **Connectivity Constraints:** Remote/offline deployments (e.g., mobile apps in rural areas, satellites) cannot easily receive frequent updates.
5. **Availability / Latency of Updates:** On a 24-hour retrain cycle, breaking events (e.g., viral news at 9:00 AM) aren't reflected until the next day — far too slow.

---

## Batch vs Online Learning — High-Level Trade-offs

| Aspect | Batch Learning (Offline) | Online Learning (Incremental) |
|---|---|---|
| **Memory Usage** | High (full dataset in RAM) | Low (small chunks/single samples) |
| **Update Cycle** | Periodic (hours/days) | Near real-time (minutes/seconds) |
| **Retraining** | Full retrain from scratch | Incremental updates on the fly |
| **Best Fit** | Stable, static data & offline apps | Streaming, fast-changing environments |

### When to Choose What

- **Use Batch Learning:** Stable data patterns, offline apps, manageable dataset size (e.g., image classification, scientific research, static datasets).
- **Use Online Learning:** Rapidly evolving data streams requiring real-time adaptation (e.g., news feeds, stock markets, fraud detection, IoT, social media feeds).
