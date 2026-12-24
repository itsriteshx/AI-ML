# Day 11 — Tensors in Machine Learning

- **Original PDF Notes:** [`Day_11_Tensors_in_Machine_Learning.pdf`](./Day_11_Tensors_in_Machine_Learning.pdf) (36 pages)

---

## What is a Tensor?

> A **tensor** is a container for storing numerical data — a generalization of scalars, vectors, and matrices to *n* dimensions.

Key terminology:
- **Rank (`ndim`):** Number of axes/dimensions.
- **Shape:** Tuple specifying size along each axis.
- **Axis:** A specific dimension of a tensor.

---

## Tensor Hierarchy (0D → 5D)

| Rank (`ndim`) | Name | Shape Example | Typical Use Case |
|---|---|---|---|
| **0D** | **Scalar** | `()` | Single numerical value (e.g., `5`) |
| **1D** | **Vector** | `(4,)` | Single sample's feature vector |
| **2D** | **Matrix** | `(rows, cols)` | Tabular dataset, grayscale image |
| **3D** | **3D Tensor** | `(samples, timesteps, features)` | Time series data, NLP/text sequences |
| **4D** | **4D Tensor** | `(batch_size, height, width, channels)` | Batch of RGB color images |
| **5D** | **5D Tensor** | `(batch_size, frames, height, width, channels)` | Batch of videos |

---

## NumPy Examples

### 2D Tensor (Matrix)
```python
import numpy as np

mat = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
print(mat.ndim)   # 2
print(mat.shape)  # (3, 3)
```

### 3D Tensor (Stack of Matrices)
```python
tensor_3d = np.array([
    [[1, 2, 3], [4, 5, 6]],
    [[7, 8, 9], [10, 11, 12]]
])
print(tensor_3d.ndim)   # 3
print(tensor_3d.shape)  # (2, 2, 3)
```

### 4D Tensor (Batch of Color Images)
```python
# 50 RGB images of size 480x720
batch_of_images = np.zeros((50, 480, 720, 3))
print(batch_of_images.ndim)   # 4
print(batch_of_images.shape)  # (50, 480, 720, 3)
```
- `50` = batch size (images)
- `480` = height (pixels)
- `720` = width (pixels)
- `3` = color channels (R, G, B)

### 5D Tensor (Batch of Videos) — Storage Calculation
For **4 videos**, each 60 seconds at 30 FPS (`1,800` frames), resolution `480×720`, 3 RGB channels:
- Shape: `(4, 1800, 480, 720, 3)`
- Total elements: `4 × 1800 × 480 × 720 × 3 = 7,464,960,000`
- At 32-bit floats (`4 bytes` each): **~27.8 GB** uncompressed — which is why formats like MP4/MKV rely heavily on compression.
