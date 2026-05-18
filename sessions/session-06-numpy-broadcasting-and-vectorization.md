[← Previous: Session 05](session-05-numpy-fundamentals.md) | [Home](../README.md) | [Next → Session 07: Pandas Foundations](session-07-pandas-foundations.md)

# Session 06 — NumPy Broadcasting & Vectorization

> ⏱ **Estimated time:** ~90 min · **Prerequisites:** Session 05 · **Target word count:** ~2,600

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Vectorization — replacing loops with array math](#-vectorization--replacing-loops-with-array-math)
4. [The broadcasting rules](#-the-broadcasting-rules)
5. [Shape gallery — common patterns](#-shape-gallery--common-patterns)
6. [`np.where` and conditional updates](#-npwhere-and-conditional-updates)
7. [When broadcasting goes wrong](#-when-broadcasting-goes-wrong)
8. [Worked example — library-size normalization & log fold-change](#-worked-example--library-size-normalization--log-fold-change)
9. [Biotech application](#-biotech-application)
10. [Common pitfalls](#-common-pitfalls)
11. [Practice exercises](#-practice-exercises)
12. [Solutions](#-solutions)
13. [Key takeaways](#-key-takeaways)
14. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Session 05 left us with the count matrix in hand and basic per-axis summaries. The next step in any real RNA-seq workflow is **normalization** — adjusting for the fact that different samples were sequenced to slightly different depths. Without normalization, a gene can look "up-regulated" simply because its sample had more reads overall.

Normalization is, mathematically, *each column divided by that column's library size*. In a loop-based language this is a nested `for` over 12 × 6 cells. In NumPy it is one line. The mechanism that makes that line legal is **broadcasting** — the rule set that decides how arrays of different shapes interact. Master it once and every preprocessing step in the model becomes a short, transparent expression.

---

## 🎯 Learning objectives

1. State the broadcasting rules and predict the result shape for any pair.
2. Replace explicit Python loops with vectorized expressions.
3. Normalize the count matrix per-sample (library-size scaling) in one line.
4. Use `np.where` and boolean masking to update values conditionally.
5. Diagnose silent broadcasting bugs (right shape, wrong axis).

---

## 🚀 Vectorization — replacing loops with array math

**Vectorization** means expressing a computation as whole-array operations instead of element-wise Python loops. The same answer; far less code; usually 10–100× faster.

```python
import numpy as np
counts = np.array([[320, 305, 315, 980, 1020, 1005],
                   [605, 590, 620, 220, 240, 210]])

# loop version — works, but reads as plumbing
out = np.empty_like(counts, dtype=float)
for i in range(counts.shape[0]):
    for j in range(counts.shape[1]):
        out[i, j] = counts[i, j] * 2.0

# vectorized version — same result, one line
out = counts * 2.0
```

> 📘 **Vectorization.** Writing array expressions whose body executes element-wise in compiled C, rather than looping in Python. Code becomes shorter, faster, and closer to the mathematical statement.

The general rule of thumb: **if you find yourself writing `for i in range(arr.shape[0])`, there is almost certainly a vectorized way to express it.**

---

## 📐 The broadcasting rules

When two arrays differ in shape, NumPy tries to **broadcast** the smaller against the larger before doing element-wise math. The rules are short:

> 📘 **Broadcasting rules.**
> 1. Align the shapes **from the right**. Prepend 1s to the shorter shape until they have the same number of dimensions.
> 2. Two dimensions are *compatible* if they are **equal** or one of them is **1**.
> 3. The result shape is the **maximum** along each dimension. A dimension of size 1 is virtually replicated to match the other.
> 4. If any dimension fails (1) or (2), NumPy raises `ValueError: operands could not be broadcast together`.

Two worked walk-throughs:

**Case A.** `(12, 6) + (6,)` — add a length-6 vector to every row.

```
shapes:   (12, 6)
            (6,)        # right-align
becomes:  (12, 6)
          ( 1, 6)       # prepend 1 to the shorter
result:   (12, 6)       # 12 vs 1 → 12; 6 vs 6 → 6 ✔
```

**Case B.** `(12, 6) / (12, 1)` — divide each row by a per-row value (e.g., per-gene mean).

```
shapes:   (12, 6)
          (12, 1)
result:   (12, 6)       # 12 vs 12 → 12; 6 vs 1 → 6 ✔
```

**Case C.** `(12, 6) * (12,)` — *fails*.

```
shapes:   (12, 6)
              (12,)
right-align:  (12, 6)
              ( 1,12)   # ← prepended on the LEFT
result:   12 vs 12 ✔; 6 vs 12 ✘  → ValueError
```

That third case is the most common surprise: a `(12,)` vector aligns with the *last* axis (length 6), not the one you mentally intended. To make it work, reshape to `(12, 1)` (a column vector) — either with `keepdims=True` on the reduction that produced it, or with `vec[:, None]`.

---

## 🖼 Shape gallery — common patterns

A short catalogue of the shape combinations you will use most.

| Operation | Shapes | Result | Meaning |
|-----------|--------|--------|---------|
| Scalar add | `(12, 6)` + scalar | `(12, 6)` | shift everything by a constant |
| Per-sample normalize | `(12, 6)` / `(6,)` | `(12, 6)` | divide each column by its scalar |
| Per-gene centre | `(12, 6)` − `(12, 1)` | `(12, 6)` | subtract per-gene mean from each row |
| Pairwise diff (broadcasted outer) | `(12, 1)` − `(1, 12)` | `(12, 12)` | all gene-gene differences |
| Boolean mask | `(12, 6)` > `(12, 1)` | `(12, 6)` boolean | per-gene "above own mean?" mask |

The pairwise-difference row is worth pausing on. `arr[:, None] - arr[None, :]` is how you build any *all-pairs* operation — gene-gene distances, sample-sample similarities, the inner machinery of any clustering or PCA-style computation.

---

## 🎚 `np.where` and conditional updates

`np.where(condition, x, y)` is the array equivalent of `x if condition else y`, applied element-wise.

```python
counts = np.array([[320, 305, 0, 980, 1020, 1005],
                   [  5,   8, 6,   3,    4,    2]])

# replace anything below 10 with 1 (a pseudocount)
safe = np.where(counts < 10, 1, counts)
```

For pure replacement based on a mask, direct boolean indexing is even shorter:

```python
counts[counts < 10] = 1     # in-place; only modifies low values
```

> ⚠️ **In-place vs. functional.** `arr[mask] = x` mutates the array. `np.where(mask, x, arr)` returns a new array. Pick the one your downstream code expects — Session 03's "push side effects to the edges" still applies.

`np.where` also accepts a single-argument form: `np.where(condition)` returns the *indices* where the condition is true — handy for `argwhere`-style lookups.

---

## 🧨 When broadcasting goes wrong

There are two failure modes worth recognizing.

**Loud failure — `ValueError`.** Two shapes are simply not compatible. NumPy refuses, and the traceback names both shapes. This is the easy case: read the error, fix the shape (usually via `[:, None]` or `keepdims=True`).

**Silent failure — wrong axis matches.** When both shapes *could* broadcast but the alignment is not what you wanted. The clearest illustration:

```python
counts  = np.array([[100, 200, 300],
                    [400, 500, 600]])           # (2, 3) — 2 genes × 3 samples
lib     = np.array([500, 1100])                 # (2,)   — per-gene total, NOT per-sample
counts / lib                                    # ValueError — would-be silent, isn't
```

But change `lib` to length 3 and the bug becomes silent:

```python
sample_tot = np.array([500, 700, 900])          # (3,)  — per-sample total
counts / sample_tot                              # ✔ correct: each column / its total

# vs. accidentally building a per-GENE total of the same length:
fake_3 = np.array([600, 1500, 0])
counts / fake_3                                  # also broadcasts — but wrong!
```

NumPy cannot tell whether the alignment is *semantically* right; it only checks shape compatibility. The remedy is a discipline:

- After any reduction, *immediately* either name the result with the axis you collapsed (`per_sample_total`, `per_gene_mean`) and / or use `keepdims=True` to preserve a column/row shape.
- Print the shape (`arr.shape`) before any non-trivial broadcasting step until the habit is wired in.

---

## 🧪 Worked example — library-size normalization & log fold-change

Putting it together on the 12 × 6 matrix from `data/rnaseq_counts.md`. Same matrix as Session 05.

```python
import numpy as np

counts = np.array([
    [2510,2480,2530,2495,2515,2470], [1810,1790,1825,1805,1780,1820],
    [1490,1505,1480,1495,1510,1485], [2210,2195,2225,2200,2215,2190],
    [ 320, 305, 315, 980,1020,1005], [ 145, 160, 150, 720, 745, 690],
    [ 280, 295, 270, 610, 595, 640], [ 410, 425, 395, 780, 760, 815],
    [ 605, 590, 620, 220, 240, 210], [1850,1900,1820, 560, 580, 545],
    [1420,1395,1450, 480, 510, 495], [  95, 110,  88, 130, 105, 145],
])
symbols  = np.array(["ACTB","GAPDH","B2M","RPL13","TP53","CDKN1A",
                     "BAX","VEGFA","BCL2","MKI67","MYC","IL6"])
is_treat = np.array([False,False,False, True, True, True])

# 1) library-size normalization — each column ÷ its total, scaled to mean lib size
lib_size  = counts.sum(axis=0)                     # shape (6,)
scale     = lib_size.mean() / lib_size             # shape (6,) — per-sample correction
norm      = counts * scale                         # (12,6) * (6,)   → (12,6)  ✔

# 2) per-gene means under each condition (boolean column selection)
ctrl_mean  = norm[:, ~is_treat].mean(axis=1)       # shape (12,)
treat_mean = norm[:,  is_treat].mean(axis=1)       # shape (12,)

# 3) log2 fold-change with a pseudocount to keep log defined
eps      = 1.0
log2_fc  = np.log2((treat_mean + eps) / (ctrl_mean + eps))   # shape (12,)

# 4) rank — top 3 up, top 3 down by log2 fold-change
order  = np.argsort(log2_fc)
print("DOWN:", symbols[order[:3]],   log2_fc[order[:3]].round(2))
print("UP  :", symbols[order[-3:]], log2_fc[order[-3:]].round(2))
```

*Expected output (illustrative rounding):* `DOWN: ['BCL2' 'MYC' 'MKI67'] [-1.45 -1.51 -1.71]`, `UP: ['BAX' 'CDKN1A' 'TP53'] [1.16 2.27 1.68]`.

Every step in this block is a single broadcasted expression. The biology — *normalize for depth, compare conditions, summarize on a log scale* — has stopped being plumbing and started being one line each.

---

## ⚡ Biotech application

The two preprocessing steps in lines 1 and 3 are not toy choices. **Library-size normalization** is the minimum correction any RNA-seq analysis applies before comparing samples — without it, the comparison is dominated by sequencing depth differences. **Adding a pseudocount before `log2`** is the standard trick that keeps zero counts from blowing up the logarithm; serious tools (DESeq2, edgeR) elaborate on this same idea with shrinkage estimators. Once broadcasting feels natural, none of these transforms is bigger than two lines of NumPy.

---

## ⚠️ Common pitfalls

> ⚠️ **`(12,)` is not `(12, 1)`.** A length-12 vector broadcasts against the *last* axis. To broadcast against rows, use `vec[:, None]` or `keepdims=True` upstream.

> ⚠️ **Division by zero.** `counts / lib_size` raises `RuntimeWarning` (not an error) and produces `inf` / `nan`. Add a pseudocount, or filter zero-library samples out first.

> ⚠️ **`log(0) = -inf`, `log(negative) = nan`.** Always pseudocount before log.

> ⚠️ **In-place mutation surprises callers.** `counts[counts < 10] = 1` modifies *the array your caller passed in*. Either copy first or document the side effect.

> ⚠️ **Silent shape match.** `counts / sample_total` and `counts / gene_total` may both broadcast — but only one is biologically correct. Name your intermediates and print shapes when in doubt.

---

## ✍ Practice exercises

Use the 12 × 6 `counts`, `symbols`, and `is_treat` from the worked example. Solutions follow.

1. **(easy)** Add the scalar 100 to every element of `counts`. State the result's shape *before* running the code.
2. **(easy)** Centre each gene: subtract each gene's mean across all six samples from each of its values. Use `keepdims=True`. Verify that each row of the centred matrix sums to ~0.
3. **(medium)** Library-size normalize the matrix to a common total. Confirm that every column of the result has the same sum (within floating-point tolerance).
4. **(medium-hard)** Compute log2 fold-change (with pseudocount 1.0) for every gene from the normalized matrix. Print the symbols and rounded fold-changes for the three most up-regulated and three most down-regulated genes.
5. **(harder)** Build a `(12, 12)` matrix of pairwise *absolute* differences between per-gene mean expression values: `M[i, j] = |mean_i − mean_j|`. Use only broadcasting (no loops). Confirm `M[i, i] == 0` and `M[i, j] == M[j, i]`.

---

### 🔓 Solutions

```python
import numpy as np
# (counts, symbols, is_treat as in the worked example)

# 1. result is (12, 6); a scalar broadcasts against any shape.
print((counts + 100).shape)            # (12, 6)

# 2.
gene_mean = counts.mean(axis=1, keepdims=True)    # (12, 1)
centred   = counts - gene_mean                    # (12, 6)
print(np.round(centred.sum(axis=1), 6))           # array of zeros (within float error)

# 3.
lib_size = counts.sum(axis=0)                     # (6,)
norm     = counts * (lib_size.mean() / lib_size)  # (12,6)
print(np.round(norm.sum(axis=0)))                 # all six values equal to lib_size.mean()

# 4.
ctrl_mean  = norm[:, ~is_treat].mean(axis=1)
treat_mean = norm[:,  is_treat].mean(axis=1)
log2_fc    = np.log2((treat_mean + 1) / (ctrl_mean + 1))
order = np.argsort(log2_fc)
print("DOWN:", symbols[order[:3]],  log2_fc[order[:3]].round(2))
print("UP  :", symbols[order[-3:]], log2_fc[order[-3:]].round(2))

# 5.
mu = counts.mean(axis=1)                          # (12,)
M  = np.abs(mu[:, None] - mu[None, :])            # (12, 1) - (1, 12) -> (12, 12)
print(M.shape, np.allclose(M, M.T))               # (12, 12) True
print(np.diag(M))                                 # all zeros
```

`np.allclose(a, b)` checks equality within floating-point tolerance — preferable to `==` for float arrays.

---

## 🔑 Key takeaways

- Vectorization swaps Python loops for array expressions — shorter, faster, closer to the math.
- Broadcasting aligns shapes from the right; dimensions match if equal *or* one is 1; the result takes the max along each axis.
- `(N,)` aligns with the *last* axis. To align with rows, use `vec[:, None]` or `keepdims=True`.
- `np.where(cond, x, y)` is the ternary; `arr[mask] = x` is the in-place equivalent.
- The same shape can broadcast for the wrong reason — name intermediates and check `.shape` during preprocessing.
- Library-size normalization and log-fold-change are short, broadcasted one-liners.

---

## ➡️ Looking ahead

Session 07 introduces **Pandas** — the same matrix and metadata you have been juggling as NumPy arrays plus parallel label lists, now bundled into a single labelled `DataFrame` with `.loc` lookups and CSV I/O.

---

[← Previous: Session 05](session-05-numpy-fundamentals.md) | [Home](../README.md) | [Next → Session 07: Pandas Foundations](session-07-pandas-foundations.md)
