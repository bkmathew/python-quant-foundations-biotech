[← Previous: Session 09](session-09-matplotlib-visualization.md) | [Home](../README.md) | [Next → Session 11: Probability & Statistics](session-11-probability-and-statistics.md)

# Session 10 — Linear Algebra Intuition for Biology

> ⏱ **Estimated time:** ~100 min · **Prerequisites:** Sessions 05–06 · **Target word count:** ~2,800

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Vectors — lists with a geometry](#-vectors--lists-with-a-geometry)
4. [Dot product — three views of one operation](#-dot-product--three-views-of-one-operation)
5. [Cosine similarity](#-cosine-similarity)
6. [Matrices — data and transformation](#-matrices--data-and-transformation)
7. [Matrix multiplication](#-matrix-multiplication)
8. [The count matrix as a geometric object](#-the-count-matrix-as-a-geometric-object)
9. [PCA in pictures](#-pca-in-pictures)
10. [Worked example — sample similarity & a two-line PCA](#-worked-example--sample-similarity--a-two-line-pca)
11. [Biotech application](#-biotech-application)
12. [Common pitfalls](#-common-pitfalls)
13. [Practice exercises](#-practice-exercises)
14. [Solutions](#-solutions)
15. [Key takeaways](#-key-takeaways)
16. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Every quantitative move you have learned so far — broadcasting, normalization, fold-change — has treated the count matrix as a *table*. Linear algebra asks you to also treat it as a *shape* in space, where each row is a point or arrow with a length and a direction. The reward is that questions which sound geometric ("are these two samples similar?", "what is the dominant pattern of variation across samples?") become arithmetic on vectors and matrices — and that is what almost every dimensionality-reduction or similarity method in genomics actually computes underneath.

This session is concept-first. We use the same 12 × 6 matrix and only the operations NumPy already gives you, but reinterpret them geometrically. No proofs.

---

## 🎯 Learning objectives

1. Interpret a 1-D NumPy array as both a list and a point/arrow in n-dimensional space.
2. Compute and read three meanings of the dot product: sum, projection, similarity.
3. Compute cosine similarity and understand its scale-invariance.
4. Multiply matrices; predict result shape from input shapes.
5. View the count matrix as a set of gene vectors in sample-space (or vice versa).
6. Build intuition for PCA as projection onto a small set of variance-preserving directions.

---

## 📍 Vectors — lists with a geometry

A **vector** of length *n* is a list of *n* numbers — and equivalently, a point (or an arrow from the origin) in *n*-dimensional space.

```python
import numpy as np
tp53 = np.array([320, 305, 315, 980, 1020, 1005])   # 6-D vector
```

TP53's row of counts is a single point in a 6-dimensional space whose axes are the six samples. You cannot picture 6-D directly, but every operation that holds in 2-D or 3-D — distance, angle, projection — still works.

Three operations are foundational.

```python
a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 0.0, 5.0])

a + b              # element-wise addition: [5, 2, 8]
2.5 * a            # scalar multiplication: stretch by 2.5
np.linalg.norm(a)  # length (Euclidean norm) = sqrt(1+4+9) = 3.74
```

> 📘 **Norm.** The length of a vector. The default Euclidean norm `||v||` is `sqrt(sum(v[i]**2))`. Other norms exist (`||v||_1`, `||v||_inf`), but Euclidean is what "distance" usually means.

The **distance** between two vectors is the norm of their difference: `np.linalg.norm(a - b)`.

---

## ✖️ Dot product — three views of one operation

The dot product takes two vectors of the same length and returns a single number.

```
dot(a, b) = a[0]*b[0] + a[1]*b[1] + ... + a[n-1]*b[n-1]
```

In NumPy: `a @ b` or `np.dot(a, b)`.

Three interpretations to keep in mind simultaneously.

**1. Pure sum.** Multiply element-wise, then sum. The mechanical definition.

**2. Projection.** `dot(a, b)` is the length of the projection of `a` onto `b` (times the length of `b`). When `b` is a unit vector (`||b|| = 1`), the dot product is exactly *"how much of `a` points in the direction of `b`"*.

**3. Similarity.** The geometric identity:

```
dot(a, b) = ||a|| * ||b|| * cos(theta)
```

means the dot product is large and positive when `a` and `b` point in similar directions, near zero when they are perpendicular, and large and negative when they point opposite. This is the basis of nearly every "similarity score" in genomics.

```python
np.dot([1,0,0], [1,0,0])    # 1 — identical direction
np.dot([1,0,0], [0,1,0])    # 0 — perpendicular
np.dot([1,0,0], [-1,0,0])   # -1 — opposite
```

> 📘 **Dot product.** A scalar produced by element-wise multiplication and summation of two same-length vectors. Equivalently, the product of the vectors' lengths and the cosine of the angle between them.

---

## 🧭 Cosine similarity

Cosine similarity strips out the *length* and keeps only the *direction*:

```
cos_sim(a, b) = dot(a, b) / (||a|| * ||b||)
```

Range: `-1` (opposite) to `+1` (parallel). It is **scale-invariant** — scaling either vector by a positive constant does not change it. Useful when you care about pattern shape, not magnitude.

```python
def cosine_sim(a, b):
    return (a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))

cosine_sim(np.array([1,2,3]),
           np.array([2,4,6]))    # 1.0 — same direction, scaled
```

For RNA-seq, cosine similarity says *"do these two genes vary across samples in the same pattern?"* — independent of which one is more highly expressed overall.

---

## 🗂 Matrices — data and transformation

A matrix is a 2-D array of numbers. It has two complementary readings.

**As data.** Every row (or every column) is a vector. The 12 × 6 count matrix is *12 vectors in 6-D sample-space* (rows) or, equivalently, *6 vectors in 12-D gene-space* (columns). The same numbers; different viewpoint.

**As a transformation.** A matrix `A` of shape `(m, k)` is a function that takes a `k`-D vector and produces an `m`-D vector: `y = A @ x`. Multiplying by `A` rotates, stretches, projects, or otherwise rearranges the input. PCA, clustering, and any linear model are at heart "find a useful transformation".

For RNA-seq the *data* reading dominates, but the *transformation* reading matters whenever you reduce dimensions.

---

## 🧱 Matrix multiplication

Two compatible matrices combine into one.

```
shape rule:   A @ B
              (m, k) @ (k, n)  →  (m, n)
              ^---inner dims must match
```

The result's `(i, j)` entry is the dot product of row `i` of `A` with column `j` of `B`.

```python
A = np.array([[1, 2],
              [3, 4],
              [5, 6]])     # (3, 2)
B = np.array([[7, 8, 9, 0],
              [1, 2, 3, 4]])    # (2, 4)
A @ B    # (3, 4)
```

> ⚠️ **`@` vs `*`.** `A @ B` is matrix multiplication. `A * B` is **element-wise** — requires matching shape (or broadcasting), and is a completely different operation. The two get mixed up constantly.

Two specific matrix products to recognize:

- `A @ A.T` for a real-valued matrix `A` of shape `(m, n)` produces an `(m, m)` matrix of dot products between every pair of *rows* of `A`. Useful for row-row similarity.
- `A.T @ A` produces an `(n, n)` matrix of column-column dot products — the basis of the covariance matrix once `A` is mean-centred.

---

## 🧬 The count matrix as a geometric object

Time to apply this to our data.

```python
counts = np.array([
    [2510,2480,2530,2495,2515,2470], [1810,1790,1825,1805,1780,1820],
    [1490,1505,1480,1495,1510,1485], [2210,2195,2225,2200,2215,2190],
    [ 320, 305, 315, 980,1020,1005], [ 145, 160, 150, 720, 745, 690],
    [ 280, 295, 270, 610, 595, 640], [ 410, 425, 395, 780, 760, 815],
    [ 605, 590, 620, 220, 240, 210], [1850,1900,1820, 560, 580, 545],
    [1420,1395,1450, 480, 510, 495], [  95, 110,  88, 130, 105, 145],
])
```

Two readings:

- **Row view.** Each of the 12 rows is a point in 6-D sample-space. Genes that change in lock-step (BAX, TP53, CDKN1A all up under treatment) will have nearby directions; housekeeping genes will share another cluster of directions.
- **Column view.** Each of the 6 columns is a point in 12-D gene-space. Control samples `ctrl_1..3` form a tight cluster; treated samples `treat_1..3` form another. The structure we care about lives in *the gap between these two clouds.*

Cosine similarity between rows of `counts` tells you which genes covary. Cosine similarity between columns tells you which samples are alike.

---

## 🌀 PCA in pictures

**PCA — Principal Component Analysis** — finds the directions in space along which the data varies most. The first principal component is the single direction that captures the largest spread of points; the second is the next direction, perpendicular to the first, that captures the most of what remains; and so on.

> 📘 **Principal component.** A direction (a unit vector) in the data's space, chosen so that projecting the data onto that direction maximizes the variance of the projected values. Successive components are mutually perpendicular.

In RNA-seq, the typical picture: take the 6 sample-vectors (each a point in 12-D gene-space), centre them by subtracting the mean, and project onto the first two principal components. You get six points in 2-D. If the experiment worked, control points cluster on one side, treated on the other, and the first component aligns with the control-vs-treated axis. If the experiment failed, you instead see clustering by *batch* — a classic signal of a technical confound.

The actual computation in NumPy is two lines (shown in the worked example below). For the intuition: PCA is just *projection onto a low-dimensional subspace chosen to preserve variance*. Once you can see it that way, every downstream method that involves "embeddings" or "components" (t-SNE, UMAP, factor analysis) becomes recognizable as a variation on the same idea.

---

## 🧪 Worked example — sample similarity & a two-line PCA

```python
import numpy as np
import matplotlib.pyplot as plt

# (counts as above)
samples  = ["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"]
is_treat = np.array([False,False,False,True,True,True])

# --- (a) Sample-sample cosine similarity ---------------------------
def normalize_rows(X):
    return X / np.linalg.norm(X, axis=1, keepdims=True)

S = counts.T                                        # (6, 12) — samples as rows
S_unit = normalize_rows(S)
sim = S_unit @ S_unit.T                             # (6, 6) cosine sim
print(np.round(sim, 3))
# Expect: top-left 3×3 block (ctrl–ctrl) and bottom-right 3×3 block
# (treat–treat) close to 1; off-diagonal 3×3 blocks slightly lower.

# --- (b) Two-line PCA on samples ----------------------------------
X = counts.T.astype(float)                          # (6, 12)
X_c = X - X.mean(axis=0)                            # center each gene to mean 0
U, sigma, Vt = np.linalg.svd(X_c, full_matrices=False)
scores = U[:, :2] * sigma[:2]                       # (6, 2) — sample coords in PC1/PC2

# --- (c) Plot ------------------------------------------------------
fig, ax = plt.subplots(figsize=(5, 5))
colors = ["steelblue" if not t else "crimson" for t in is_treat]
ax.scatter(scores[:, 0], scores[:, 1], c=colors, s=80, edgecolor="black")
for (x, y), name in zip(scores, samples):
    ax.annotate(name, (x, y), xytext=(5, 5), textcoords="offset points")
ax.axhline(0, color="grey", lw=0.5); ax.axvline(0, color="grey", lw=0.5)
ax.set_xlabel(f"PC1 ({sigma[0]**2 / (sigma**2).sum() * 100:.1f}% var)")
ax.set_ylabel(f"PC2 ({sigma[1]**2 / (sigma**2).sum() * 100:.1f}% var)")
ax.set_title("Samples in PC1–PC2 space")
```

*Expected:* the cosine-similarity matrix shows two tight blocks. The PCA scatter shows three blue dots (controls) clearly separated from three red dots (treated) along PC1 — the dominant axis of variation lines up with the experimental design, exactly as you would hope.

`np.linalg.svd` is the most numerically stable way to do PCA. `U[:, :k] * sigma[:k]` gives the sample coordinates in the first `k` components.

---

## ⚡ Biotech application

The two-line PCA above is *the* first diagnostic plot of any high-throughput experiment. If samples separate by condition along PC1, the experiment carries the signal you designed for. If they separate by batch, by sequencing date, or by something you cannot identify, you have a confound to investigate before any per-gene story is trustworthy. Single-cell tools like Scanpy / Seurat extend this same idea — start with PCA on the (centred, scaled) expression matrix, then layer non-linear embeddings on top.

---

## ⚠️ Common pitfalls

> ⚠️ **`@` vs `*`.** `A @ B` is matrix multiply; `A * B` is element-wise. Mixing them up gives shape-correct nonsense.

> ⚠️ **Row vs. column orientation.** Always state whether your matrix is `(samples × genes)` or `(genes × samples)` before any operation. PCA conventions vary across textbooks; pick one and stick to it.

> ⚠️ **Forgetting to centre before PCA.** Without subtracting the per-feature mean, the first component drifts toward the data's overall offset rather than its structure.

> ⚠️ **Cosine similarity ignores magnitude.** Two genes can have cosine similarity ≈ 1 while differing in absolute expression by orders of magnitude. Sometimes that is what you want; sometimes it hides real biology.

> ⚠️ **Numerical instability on huge matrices.** Computing `A.T @ A` and then eigen-decomposing is fine for our 12 × 6 example but unstable at scale. Use `np.linalg.svd` directly on the centred data instead.

---

## ✍ Practice exercises

Use the same `counts`, `symbols`, `samples`, `is_treat` as the worked example. Solutions follow.

1. **(easy)** Compute the Euclidean length (norm) of TP53's six-count row. Then compute the Euclidean distance between the TP53 and ACTB rows.
2. **(easy)** Compute the dot product of TP53 and ACTB rows directly with `@`. Express it as `||TP53|| * ||ACTB|| * cos(theta)` — i.e., divide out the norms to recover `cos(theta)`.
3. **(medium)** Compute the 12 × 12 cosine-similarity matrix among genes. Print all (i, j) pairs with `i < j` whose similarity exceeds 0.99 — you should see the four housekeeping genes cluster together.
4. **(medium-hard)** Compute the 6 × 6 sample-sample cosine-similarity matrix. Print it rounded to 3 decimals; confirm that the average intra-condition similarity is higher than the average cross-condition similarity.
5. **(harder)** Run the two-line PCA on `counts.T`. Print the percentage of total variance explained by PC1 and PC2. Verify that PC1's sign is consistent with the control vs. treated split (all control scores have one sign, all treated the other).

---

### 🔓 Solutions

```python
import numpy as np
# (counts, symbols, samples, is_treat as in the worked example)

# 1.
tp53 = counts[4]; actb = counts[0]
print(np.linalg.norm(tp53))               # ~1789
print(np.linalg.norm(tp53 - actb))        # ~4290

# 2.
dot = tp53 @ actb
cos = dot / (np.linalg.norm(tp53) * np.linalg.norm(actb))
print(dot, round(cos, 3))                 # cos ≈ 0.94 — same direction, mostly

# 3.
X = counts / np.linalg.norm(counts, axis=1, keepdims=True)
sim = X @ X.T
i, j = np.where((sim > 0.99) & np.triu(np.ones_like(sim, bool), k=1))
for a, b in zip(i, j):
    print(symbols[a], "—", symbols[b], round(sim[a, b], 3))
# ACTB-GAPDH, ACTB-B2M, ACTB-RPL13, GAPDH-B2M, ... (housekeeping cluster)

# 4.
S = counts.T / np.linalg.norm(counts.T, axis=1, keepdims=True)
sim = S @ S.T
print(np.round(sim, 3))
mask_intra = np.zeros_like(sim, dtype=bool)
mask_intra[:3, :3] = True; mask_intra[3:, 3:] = True
np.fill_diagonal(mask_intra, False)
print("intra-mean :", round(sim[mask_intra].mean(), 4))
print("cross-mean :", round(sim[~mask_intra & ~np.eye(6, dtype=bool)].mean(), 4))

# 5.
X = counts.T.astype(float)
X_c = X - X.mean(axis=0)
U, s, Vt = np.linalg.svd(X_c, full_matrices=False)
var_explained = s**2 / (s**2).sum()
print("PC1, PC2 var:", np.round(var_explained[:2] * 100, 1), "%")
scores_pc1 = U[:, 0] * s[0]
print("PC1 scores by sample:", np.round(scores_pc1, 1))
# Expect PC1 to capture >80% of variance; signs split cleanly by condition.
```

`np.triu(..., k=1)` masks the upper triangle excluding the diagonal — a clean way to enumerate unordered pairs.

---

## 🔑 Key takeaways

- A vector is simultaneously a list of numbers and a point/arrow in *n*-D space.
- The dot product has three faces: element-wise sum, projection, and similarity (`||a|| ||b|| cos θ`).
- Cosine similarity = dot product divided by both norms — scale-invariant.
- Matrices are data *and* transformations. `(m, k) @ (k, n) → (m, n)`. `@` is matmul, `*` is element-wise.
- The count matrix viewed geometrically: rows = genes-as-vectors-in-sample-space; columns = samples-as-vectors-in-gene-space.
- PCA is "projection onto the directions of maximum variance". `np.linalg.svd` on the centred matrix does it in two lines.
- A PC1–PC2 plot is the first diagnostic any RNA-seq experiment should produce.

---

## ➡️ Looking ahead

Session 11 turns from geometry to **probability and statistics** — variance, distributions, conditional probability, and a first comparison test on a single gene. This is what we will need to turn "TP53 looks up" into "TP53 is up with high confidence."

---

[← Previous: Session 09](session-09-matplotlib-visualization.md) | [Home](../README.md) | [Next → Session 11: Probability & Statistics](session-11-probability-and-statistics.md)
