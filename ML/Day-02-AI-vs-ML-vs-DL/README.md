# Day 02 — AI vs Machine Learning vs Deep Learning

- **Original PDF Notes:** [`Day_02_AI_vs_ML_vs_DL.pdf`](./Day_02_AI_vs_ML_vs_DL.pdf) (11 pages)

---

## Hierarchical Relationship

```text
Artificial Intelligence (AI)      ← Outermost circle
  └── Machine Learning (ML)       ← Subset of AI
        └── Deep Learning (DL)    ← Subset of ML
```

- All **Deep Learning** is Machine Learning.
- All **Machine Learning** is Artificial Intelligence.
- Not all AI is ML (e.g., rule-based expert systems), and not all ML is DL (e.g., Linear Regression, Decision Trees, SVM).

---

## 1. Artificial Intelligence (AI)

- **Definition:** The broadest field aimed at creating machines capable of tasks that typically require human intelligence (problem-solving, reasoning, creativity, pattern recognition).
- **Historical Era (1950s–1980s — Symbolic AI / Expert Systems):**
  - Relied on hand-coded `IF-THEN` rules created by domain experts (e.g., early chess programs, IBM Watson).
- **Limitations:** Worked only for narrow, well-defined problems; failed on ambiguous tasks like image and voice recognition; heavy manual rule maintenance.

---

## 2. Machine Learning (ML)

- **Definition:** A subset of AI that uses statistical techniques to learn patterns from data without explicit rule programming.
- **How It Works:** Feed labeled data → algorithm discovers patterns → generates a model that predicts on new data.
- **Key Limitation — Manual Feature Engineering:** Humans must manually select and engineer relevant features (e.g., `CGPA`, `certifications`, `internships` for placement prediction), which requires domain expertise.
- **Data Scaling:** Improves quickly on small-to-medium data, then **plateaus** after a certain data volume.

---

## 3. Deep Learning (DL)

- **Definition:** A subset of ML inspired by biological neural networks, built using multi-layer Artificial Neural Networks (ANNs). Basic unit: **Perceptron**.
- **Key Innovation — Automatic Feature Extraction:**
  - No manual feature engineering required; learns hierarchical representations layer by layer:
    - *Layer 1:* edges and gradients
    - *Middle layers:* corners, textures, eyes/nose/ears
    - *Final layer:* high-level object recognition (e.g., `"Cat" — 99.8%`)
- **Why DL Boomed (Post-2008):** Breakthrough performance in computer vision, object detection, NLP, and speech recognition, powered by big data and GPUs/TPUs.
- **Requirements:** Massive datasets and significant computational power.

---

## Comparison Table

| Aspect | Traditional AI | Machine Learning | Deep Learning |
|---|---|---|---|
| **Data Requirements** | Minimal (expert rules) | Moderate (hundreds–thousands) | Large (thousands–millions) |
| **Feature Engineering** | Manual rule creation | Manual feature selection | Automatic feature extraction |
| **Interpretability** | High (explicit rules) | Medium | Low (black box) |
| **Compute Power** | Low | Medium | Very High (GPUs/TPUs) |
| **Performance with Data** | Constant | Improves then plateaus | Keeps improving with scale |
| **Domain Expertise** | Very High | High | Medium |
| **Maintenance** | High (manual updates) | Medium | Low (self-adapting) |
| **Examples** | Chess engines, expert systems | Spam filters, recommendations, credit scoring | GPT models, self-driving cars, image classification |

---

## Dog Recognition Example

- **Traditional AI:** Manually write `IF floppy ears AND tail wags AND barks THEN dog`.
- **Machine Learning:** Manually extract features from labeled images and train SVM / Decision Tree.
- **Deep Learning:** Feed raw pixels directly into a neural network; layers automatically learn edges → parts → dog.

---

## When to Use What

- **Traditional AI:** Clear rules, limited data, interpretability is critical.
- **Machine Learning:** Moderate data, identifiable features (e.g., banking, insurance, tabular data).
- **Deep Learning:** Massive data, hard-to-define features (images, audio, text, video).

> **Key Takeaway:** DL is not always better — choose based on data availability, compute resources, problem complexity, and interpretability needs.
