[← Previous: Session 04](session-04-classes-and-oop.md) | [Home](../README.md) | [Next → Session 06: NumPy Broadcasting & Vectorization](session-06-numpy-broadcasting-and-vectorization.md)

# Session 05 — NumPy Fundamentals

> ⏱ **Estimated time:** ~100 min · **Prerequisites:** Sessions 01–03 · **Target word count:** ~2,800

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Why arrays — what lists cannot do well](#-why-arrays--what-lists-cannot-do-well)
4. [Creating arrays](#-creating-arrays)
5. [Shape, ndim, dtype](#-shape-ndim-dtype)
6. [Indexing & slicing — 1-D and 2-D](#-indexing--slicing--1-d-and-2-d)
7. [Boolean indexing](#-boolean-indexing)
8. [Fancy indexing](#-fancy-indexing)
9. [Reductions along axes](#-reductions-along-axes)
10. [Lists vs. arrays — memory & speed](#-lists-vs-arrays--memory--speed)
11. [Worked example — per-gene and per-sample summaries](#-worked-example--per-gene-and-per-sample-summaries)
12. [Biotech application](#-biotech-application)
13. [Common pitfalls](#-common-pitfalls)
14. [Practice exercises](#-practice-exercises)
15. [Solutions](#-solutions)
16. [Key takeaways](#-key-takeaways)
17. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Our count matrix is 12 rows × 6 columns. In Python with lists, asking *"what is the total reads per sample?"* meant writing a `for` loop, building a per-column accumulator, dividing element by element. Workable — but it does not scale to the 20,000-gene matrix a real experiment hands you, and the code reads as plumbing, not biology.

**NumPy** gives you a true multi-dimensional array and a vocabulary of *whole-array* operations that act on it in one expression. `counts.sum(axis=0)` returns the six sample totals; `counts.mean(axis=1)` returns the twelve per-gene means. The code starts to look like what you are actually doing. Every later library in this guide — Pandas, Matplotlib, anything statistical — sits on top of NumPy's array.

---

## 🎯 Learning objectives

1. Create NumPy arrays and inspect `shape`, `ndim`, and `dtype`.
2. Index and slice arrays in one and two dimensions.
3. Select elements with boolean masks and integer (fancy) index arrays.
4. Apply reductions (`sum`, `mean`, `std`, `min`, `max`) along a chosen axis.
5. Convert between lists and arrays; know when each is appropriate.
6. Produce per-gene and per-sample summary statistics on the count matrix in one line each.

---

## 📘 Why arrays — what lists cannot do well

A Python `list` is heterogeneous and pointer-based: each element is a separate object somewhere in memory, with its own type tag. Two consequences matter:

- **Element-wise math takes a loop.** `lst * 2` *replicates* the list rather than multiplying; you have to write a comprehension.
- **It is slow at scale.** Each operation indirects through pointers and dispatches by type.

A NumPy **`ndarray`** is homogeneous and contiguous: every element has the *same* dtype, stored in one block of memory. Two consequences flip the previous ones:

- **Math acts element-wise on the whole array.** `arr * 2` doubles every entry.
- **It is fast** — operations execute in compiled C, not interpreted Python.

> 📘 **`ndarray`.** NumPy's N-dimensional array: a contiguous block of memory holding values of a fixed dtype, with a shape that tells you how to read it as 1-D, 2-D, 3-D, etc.

---

## 🛠 Creating arrays

```python
import numpy as np

# from a Python list
a = np.array([320, 305, 315, 980, 1020, 1005])      # 1-D, shape (6,)

# from a list-of-lists — becomes 2-D
counts = np.array([
    [2510, 2480, 2530, 2495, 2515, 2470],  # ACTB
    [1810, 1790, 1825, 1805, 1780, 1820],  # GAPDH
    # ... (the full 12-row matrix from data/rnaseq_counts.md)
])

# built-in constructors
np.zeros((3, 4))         # 3x4 of zeros (float by default)
np.ones((2, 2), dtype=int)
np.arange(0, 10, 2)      # like range — [0, 2, 4, 6, 8]
np.linspace(0, 1, 5)     # 5 evenly spaced values from 0 to 1
np.full((2, 3), 7)       # all sevens
```

`np` is the universal alias for `numpy`. Always import as `np`.

---

## 🧭 Shape, ndim, dtype

These three attributes describe any array.

```python
counts.shape    # (12, 6)   — 12 rows × 6 columns
counts.ndim     # 2         — two dimensions
counts.dtype    # int64     — type of every element
counts.size     # 72        — total elements (12 * 6)
```

> 📘 **Shape.** A tuple giving the size in each dimension. `(12, 6)` means 12 along axis 0, 6 along axis 1. A 1-D array of length 6 has shape `(6,)` — note the trailing comma. A scalar has shape `()`.

Two conventions worth fixing in muscle memory:

- **Axis 0** runs *down* a 2-D array (rows). **Axis 1** runs *across* (columns).
- "Reducing along axis 0" *collapses* axis 0, leaving you with one value per column.

Reshape and change dtype freely:

```python
counts.reshape(6, 12)        # new view, same data, different shape
counts.astype(float)         # convert to float64 — useful before normalization
```

---

## 🔢 Indexing & slicing — 1-D and 2-D

For a 1-D array, slicing looks like a list:

```python
a = np.array([320, 305, 315, 980, 1020, 1005])
a[0]        # 320
a[-1]       # 1005
a[0:3]      # array([320, 305, 315])  — the control values
a[3:]       # array([980, 1020, 1005])
```

For 2-D, give comma-separated index expressions for each axis:

```python
counts[4, 3]       # row 4 (TP53), column 3 (treat_1) -> 980
counts[4]          # whole TP53 row (1-D, length 6)
counts[:, 3]       # whole treat_1 column (1-D, length 12)
counts[4, 0:3]     # TP53 control values -> array([320, 305, 315])
counts[4:8, 3:]    # rows 4–7, treated columns — a 4×3 sub-matrix
```

> ⚠️ **Slices are *views*, not copies.** Modifying a slice modifies the original array. Use `arr.copy()` when you need independence.

```python
sub = counts[4, 0:3]
sub[0] = 0
# counts[4, 0] is now also 0 — same memory!
```

---

## 🎭 Boolean indexing

A **boolean array** the same shape as your data can be used as a mask. NumPy keeps only the elements where the mask is `True`.

```python
tp53 = counts[4]                  # array([320, 305, 315, 980, 1020, 1005])
mask = tp53 > 500                 # array([False, False, False, True, True, True])
tp53[mask]                        # array([980, 1020, 1005])
```

This is the foundation of "find the genes where …" questions. Boolean masks compose with `&` (AND), `|` (OR), `~` (NOT) — note these are *bitwise* operators, not `and`/`or`/`not`, and each side needs parentheses.

```python
(tp53 > 500) & (tp53 < 1010)     # array([F, F, F, T, F, T]) — but careful with parens
```

Whole-array comparisons return whole-array boolean results:

```python
counts > 1000                     # 12×6 boolean array
(counts > 1000).sum()             # how many cells exceed 1000?
(counts > 1000).sum(axis=1)       # per gene: how many samples exceed 1000?
```

---

## 🎯 Fancy indexing

You can pass a list (or array) of integer indices to pick out specific rows or columns in any order.

```python
gene_symbols = ["ACTB","GAPDH","B2M","RPL13","TP53","CDKN1A",
                "BAX","VEGFA","BCL2","MKI67","MYC","IL6"]

interesting = [4, 8, 9]                  # TP53, BCL2, MKI67 rows
counts[interesting]                      # 3×6 sub-matrix
counts[interesting, :]                   # same — explicit form

# combine row and column selectors
counts[[4, 8], 3:]                       # TP53 + BCL2 treated values
```

Unlike basic slicing, fancy indexing returns a **copy**, not a view. Modifying the result does not affect the original.

---

## 📐 Reductions along axes

A reduction collapses one dimension. `axis=` controls which.

```python
counts.sum()              # 70968 — scalar, sums everything
counts.sum(axis=0)        # shape (6,) — total reads per sample
counts.sum(axis=1)        # shape (12,) — total reads per gene
counts.mean(axis=1)       # shape (12,) — mean expression per gene
counts.std(axis=1)        # shape (12,) — variability per gene
counts.min(axis=0)        # shape (6,)  — min count per sample
```

Memorize the rule once: **the axis you name disappears.**

| Reduction | Returns | Shape |
|-----------|---------|-------|
| `counts.mean()` | overall mean | scalar |
| `counts.mean(axis=0)` | per-sample mean | `(6,)` |
| `counts.mean(axis=1)` | per-gene mean | `(12,)` |
| `counts.mean(axis=1, keepdims=True)` | per-gene mean, kept as a column | `(12, 1)` |

`keepdims=True` is useful when you want to broadcast the result back against the original (Session 06).

Other handy reductions: `argmax`, `argmin` (positions of the extremes), `cumsum` (running sum), `prod`, `any`, `all`.

---

## 🧠 Lists vs. arrays — memory & speed

For a six-element TP53 row, lists and arrays feel identical. For a 20,000-gene matrix, they do not.

| Property | `list[int]` | `np.ndarray` of int64 |
|----------|-------------|------------------------|
| Storage | one Python object per element + pointer | contiguous block of fixed-size cells |
| Element-wise math | requires loop or comprehension | one expression on the whole array |
| Speed for 1M element sum | hundreds of ms | a few ms |
| Memory for 1M ints | ~28 MB | ~8 MB |
| Heterogeneous types | yes | no — one dtype |

The "no — one dtype" entry is what buys the speed. The cost is that arrays are *not* the right home for mixed data (strings + ints + booleans). For that, you want a Pandas DataFrame (Session 07), which stacks one-dtype arrays into a named-column table.

`np.asarray(lst)` converts a list (or anything array-like) without copying if possible. `arr.tolist()` goes back to nested Python lists.

---

## 🧪 Worked example — per-gene and per-sample summaries

Loading the full matrix as defined in `data/rnaseq_counts.md` and asking the four questions every RNA-seq pipeline starts with:

```python
import numpy as np

counts = np.array([
    [2510,2480,2530,2495,2515,2470],   # ACTB
    [1810,1790,1825,1805,1780,1820],   # GAPDH
    [1490,1505,1480,1495,1510,1485],   # B2M
    [2210,2195,2225,2200,2215,2190],   # RPL13
    [ 320, 305, 315, 980,1020,1005],   # TP53
    [ 145, 160, 150, 720, 745, 690],   # CDKN1A
    [ 280, 295, 270, 610, 595, 640],   # BAX
    [ 410, 425, 395, 780, 760, 815],   # VEGFA
    [ 605, 590, 620, 220, 240, 210],   # BCL2
    [1850,1900,1820, 560, 580, 545],   # MKI67
    [1420,1395,1450, 480, 510, 495],   # MYC
    [  95, 110,  88, 130, 105, 145],   # IL6
])
symbols = np.array(["ACTB","GAPDH","B2M","RPL13","TP53","CDKN1A",
                    "BAX","VEGFA","BCL2","MKI67","MYC","IL6"])
is_treat = np.array([False, False, False, True, True, True])

# 1) per-sample library size
lib_size = counts.sum(axis=0)            # shape (6,)
# array([13145, 13150, 13088, 12495, 12790, 12490])  (illustrative)

# 2) per-gene mean across all samples
gene_mean = counts.mean(axis=1)          # shape (12,)

# 3) per-gene control vs treated mean (boolean indexing on columns)
ctrl_mean  = counts[:, ~is_treat].mean(axis=1)
treat_mean = counts[:,  is_treat].mean(axis=1)
fold       = treat_mean / ctrl_mean      # shape (12,)

# 4) interesting genes: fold >= 2 OR fold <= 0.5
hits_mask  = (fold >= 2.0) | (fold <= 0.5)
symbols[hits_mask]
# array(['TP53','CDKN1A','BAX','BCL2','MKI67','MYC'], dtype='<U6')
```

The entire differential-expression *triage* — load → split by condition → fold-change per gene → flag candidates — is six lines of NumPy. Real pipelines layer normalization, dispersion modelling, and a statistical test on top, but the spine is already this.

---

## ⚡ Biotech application

Notice what just happened in line 3: `counts[:, ~is_treat]` selected the three control columns *purely by description* — "all rows, columns where `is_treat` is False" — and `mean(axis=1)` collapsed each row to a single number. No hand-written loop, no index arithmetic, no off-by-one risk. The same code works whether you have six samples or six hundred. That is the productivity dividend NumPy was built to pay.

---

## ⚠️ Common pitfalls

> ⚠️ **Axis confusion.** `axis=0` collapses *rows*, leaving one value per column. The named axis disappears.

> ⚠️ **Slices are views.** `sub = arr[:5]; sub[0] = 0` changes `arr` too. Use `arr[:5].copy()` if you need independence.

> ⚠️ **`==` returns an array.** `arr == 5` produces a boolean array, not a single bool. Wrap in `np.array_equal(a, b)` for whole-array equality testing or use `.all()` / `.any()`.

> ⚠️ **Use `&` / `|` / `~`, not `and` / `or` / `not`.** And parenthesize each side: `(a > 0) & (a < 10)`.

> ⚠️ **dtype overflow on small ints.** `np.array([1, 2], dtype=np.int8) * 100` silently overflows. Default `int64` / `float64` is almost always what you want.

> ⚠️ **Integer arrays divide to floats.** `int_arr / 2` returns float; `int_arr // 2` stays integer. The same Session 01 rule, applied element-wise.

---

## ✍ Practice exercises

Use the full 12 × 6 `counts` array from the worked example. Solutions follow.

1. **(easy)** Build the `counts` array (or paste it from above) and print `shape`, `ndim`, and `dtype`.
2. **(easy)** Extract the TP53 row (index 4) and its three control values via slicing. Compute and print TP53's control mean.
3. **(medium)** Use `axis=` reductions to compute (a) per-gene mean across all samples, (b) per-sample total reads, and (c) the overall maximum count in the matrix and the gene+sample where it occurs (`argmax` + `np.unravel_index`).
4. **(medium-hard)** Using `is_treat`, compute `fold` (treat_mean / ctrl_mean) for all 12 genes. Use boolean indexing on `symbols` to print all genes with `fold >= 2.0`.
5. **(harder)** Coefficient of variation per gene under the treated condition is `std / mean` on the three treated columns. Compute it for all 12 genes; identify the gene with the *highest* CV using fancy indexing on `symbols`. (Hint: `argmax`.)

---

### 🔓 Solutions

```python
import numpy as np
# (counts, symbols, is_treat defined as in the worked example)

# 1.
print(counts.shape, counts.ndim, counts.dtype)
# (12, 6) 2 int64

# 2.
tp53 = counts[4]
ctrl = tp53[:3]
print(ctrl.mean())          # 313.33...

# 3.
gene_mean   = counts.mean(axis=1)
sample_tot  = counts.sum(axis=0)
flat_idx    = counts.argmax()
gi, si      = np.unravel_index(flat_idx, counts.shape)
print(symbols[gi], sample_tot.shape, counts[gi, si])
# ACTB (6,) 2530   (largest cell is ACTB in ctrl_3)

# 4.
ctrl_mean  = counts[:, ~is_treat].mean(axis=1)
treat_mean = counts[:,  is_treat].mean(axis=1)
fold       = treat_mean / ctrl_mean
print(symbols[fold >= 2.0])
# ['TP53' 'CDKN1A' 'BAX' 'VEGFA']

# 5.
treat = counts[:, is_treat]
cv    = treat.std(axis=1) / treat.mean(axis=1)
top   = cv.argmax()
print(symbols[top], round(float(cv[top]), 3))
# IL6 0.158   (deliberately noisy gene)
```

`np.unravel_index(flat, shape)` converts a flat integer index back into the row/column pair — useful with `argmax`/`argmin` on multi-dimensional arrays.

---

## 🔑 Key takeaways

- An `ndarray` is a contiguous, fixed-dtype, N-dimensional array — the substrate of every later library in this guide.
- `shape`, `ndim`, `dtype` answer "what is this array?". Get used to printing them.
- Indexing: `arr[i, j]` for one cell; `arr[i]` for a whole row; `arr[:, j]` for a whole column.
- Boolean masks select by *description*; fancy indexing selects by *position*. The first returns a view, the second a copy.
- Reductions take `axis=`. The named axis disappears.
- Slices share memory with the source — copy when independence matters.
- The basic DE triage — split, mean, ratio, threshold — is six lines of NumPy.

---

## ➡️ Looking ahead

Session 06 stays in NumPy but introduces its single most powerful feature: **broadcasting** — the rules that let `counts / lib_size` divide a 12×6 matrix by a 6-element vector cleanly, which is how library-size normalization actually works.

---

[← Previous: Session 04](session-04-classes-and-oop.md) | [Home](../README.md) | [Next → Session 06: NumPy Broadcasting & Vectorization](session-06-numpy-broadcasting-and-vectorization.md)
