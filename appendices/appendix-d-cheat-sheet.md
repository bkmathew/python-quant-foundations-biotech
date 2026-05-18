[⬅ Prev: Appendix C — Dataset Reference](appendix-c-rnaseq-dataset-reference.md) | [🏠 Home](../README.md) | [Next: README ➡](../README.md)

---

# Appendix D — Cheat Sheet

One-page-style quick reference for everything the guide covers. All tables, minimal prose. Use this after you have read the relevant session at least once — these tables are reminders, not first-time explanations.

---

## 📑 Contents

1. [Python core syntax](#1-python-core-syntax)
2. [Data structures](#2-data-structures)
3. [Functions](#3-functions)
4. [Classes (OOP)](#4-classes-oop)
5. [NumPy quick reference](#5-numpy-quick-reference)
6. [Broadcasting rules](#6-broadcasting-rules)
7. [Pandas quick reference](#7-pandas-quick-reference)
8. [Matplotlib recipes](#8-matplotlib-recipes)
9. [Linear algebra primitives](#9-linear-algebra-primitives)
10. [Statistics primitives](#10-statistics-primitives)
11. [DE pipeline one-liner reference](#11-de-pipeline-one-liner-reference)

---

## 1. Python core syntax

| Concept | Syntax | Notes |
|---------|--------|-------|
| Assignment | `x = 5` | Binds a name to an object |
| Scalar types | `int`, `float`, `str`, `bool` | `bool` is a subclass of `int` |
| Arithmetic | `+  -  *  /  //  %  **` | `/` is float; `//` floor division |
| Comparison | `==  !=  <  <=  >  >=` | Returns `bool` |
| Logical | `and  or  not` | Short-circuit |
| Conditional | `if c: ... elif c: ... else: ...` | Indented blocks (4 spaces) |
| Loop | `for x in xs: ...` / `while c: ...` | `break`, `continue` exit / skip |
| Range | `range(5)`, `range(2, 10, 2)` | Lazy, not a list |
| String f-string | `f"x = {x:.2f}"` | `{var:format}` |
| Comment | `# this is a comment` | Single-line only |
| `None` | `x = None` | Use `is None`, not `== None` |
| Truthiness | empty/zero/`None` → `False` | Everything else → `True` |

---

## 2. Data structures

| Type | Literal | Mutable? | Ordered? | Best for |
|------|---------|:--------:|:--------:|----------|
| `list` | `[1, 2, 3]` | ✅ | ✅ | Ordered, changing sequences |
| `tuple` | `(1, 2, 3)` | ❌ | ✅ | Fixed records, dict keys |
| `dict` | `{"a": 1}` | ✅ | ✅ (insertion) | Key→value lookup, O(1) avg |
| `set` | `{1, 2, 3}` | ✅ | ❌ | Membership, dedup, set algebra |

**Common operations**

| Operation | List | Dict | Set |
|-----------|------|------|-----|
| Add one | `xs.append(v)` | `d[k] = v` | `s.add(v)` |
| Remove one | `xs.remove(v)` / `del xs[i]` | `del d[k]` | `s.discard(v)` |
| Membership | `v in xs` (O(n)) | `k in d` (O(1)) | `v in s` (O(1)) |
| Iterate keys/items | `for x in xs` | `for k in d` / `for k, v in d.items()` | `for x in s` |
| Length | `len(xs)` | `len(d)` | `len(s)` |
| Comprehension | `[f(x) for x in xs if p(x)]` | `{k: f(v) for k, v in d.items()}` | `{f(x) for x in xs}` |

---

## 3. Functions

| Pattern | Example |
|---------|---------|
| Positional + return | `def f(x): return x * 2` |
| Default arg | `def f(x, k=1): ...` |
| Keyword-only | `def f(x, *, k=1): ...` (`*` forces keyword) |
| `*args` (extra positional) | `def f(*args): ...` |
| `**kwargs` (extra keyword) | `def f(**kw): ...` |
| Type hints | `def f(x: int, k: float = 1.0) -> float:` |
| Docstring | `"""One-line summary. Multi-line OK."""` |
| Scope lookup order | L → E → G → B (LEGB) |
| Import a module | `import expression_utils as eu` then `eu.normalize(...)` |
| Import a name | `from scipy.stats import ttest_ind` |

---

## 4. Classes (OOP)

| Concept | Syntax |
|---------|--------|
| Define a class | `class Experiment:` |
| Constructor | `def __init__(self, counts): self.counts = counts` |
| Instance method | `def gene_row(self, gene): return self.counts.loc[gene]` |
| Instance attribute | `self.counts` (per-instance) |
| Class attribute | declared at class body level (shared) |
| String form | `def __repr__(self) -> str: ...` |
| Length | `def __len__(self) -> int: ...` |
| Equality | `def __eq__(self, other) -> bool: ...` |
| Composition | `self.cpm = to_cpm(self.counts)` (a *has-a* relationship) |
| Inheritance | `class SubExperiment(Experiment):` |
| `super().__init__(...)` | call parent constructor |

---

## 5. NumPy quick reference

```python
import numpy as np
```

| Task | Code |
|------|------|
| Array from list | `np.array([1, 2, 3])` |
| Zeros / ones / arange | `np.zeros((3,4))`, `np.ones(5)`, `np.arange(0, 10, 2)` |
| Linspace | `np.linspace(0, 1, 11)` (inclusive ends) |
| Random | `rng = np.random.default_rng(0); rng.normal(0, 1, (3,4))` |
| Shape / dim / dtype | `X.shape`, `X.ndim`, `X.dtype` |
| Reshape / transpose | `X.reshape(2, 6)`, `X.T`, `X.reshape(-1)` (flatten) |
| Basic indexing | `X[1, 2]`, `X[1:, :3]` |
| Boolean indexing | `X[X > 100]`, `X[mask]` |
| Fancy indexing | `X[[0, 3, 5]]`, `X[:, [1, 3]]` |
| Element math | `X + 1`, `X * 2`, `np.log2(X + 1)`, `np.exp(X)` |
| Where | `np.where(cond, a, b)` |
| Reductions | `X.sum()`, `X.mean(axis=0)`, `X.std(axis=1, ddof=1)`, `X.max()` |
| Argmax / argmin | `X.argmax(axis=1)` |
| Matrix multiply | `A @ B` or `np.matmul(A, B)` |
| Dot product (1D) | `a @ b` or `np.dot(a, b)` |
| Norm | `np.linalg.norm(v)` |
| SVD | `U, S, Vt = np.linalg.svd(X, full_matrices=False)` |
| Stack | `np.hstack([a, b])`, `np.vstack([a, b])`, `np.stack([...], axis=0)` |
| Copy vs view | `X[1:, :].copy()` forces an independent copy |

### Reductions and the `axis` argument

| Goal | Code | Result shape |
|------|------|--------------|
| Per-column sum | `X.sum(axis=0)` | `(ncols,)` |
| Per-row sum | `X.sum(axis=1)` | `(nrows,)` |
| Scalar total | `X.sum()` | `()` |
| Keep dims (for broadcast) | `X.sum(axis=1, keepdims=True)` | `(nrows, 1)` |

---

## 6. Broadcasting rules

For an operation between two arrays, align shapes **right-to-left**. Each dimension pair must satisfy one of:

1. The two sizes are equal.
2. One of the two sizes is 1 (it gets stretched).
3. The dimension is missing on one side (treated as 1).

| Left | Right | Result | OK? |
|------|-------|--------|-----|
| `(12, 6)` | `(6,)` | `(12, 6)` | ✅ (per-column op) |
| `(12, 6)` | `(12, 1)` | `(12, 6)` | ✅ (per-row op) |
| `(12, 6)` | `(12,)` | error | ❌ — use `[:, None]` to make it `(12, 1)` |
| `(12, 6)` | `(6, 12)` | error | ❌ — shapes don't right-align |
| `(3, 1, 5)` | `(4, 5)` | `(3, 4, 5)` | ✅ |

> ⚠️ **The silent bug.** `(12, 6) * (12,)` doesn't crash — it sometimes does the wrong thing if NumPy can right-align it (e.g. with a shape that happens to be 6). Always print shapes when in doubt.

---

## 7. Pandas quick reference

```python
import pandas as pd
```

### Creation and I/O

| Task | Code |
|------|------|
| Series from list | `s = pd.Series([1,2,3], index=["a","b","c"])` |
| DataFrame from dict | `pd.DataFrame({"a":[1,2], "b":[3,4]})` |
| Read CSV | `pd.read_csv("file.csv", index_col=0)` |
| Write CSV | `df.to_csv("file.csv")` |
| Quick shape check | `df.shape`, `df.dtypes`, `df.head()`, `df.info()` |

### Selection

| Goal | Code |
|------|------|
| Column | `df["col"]` or `df.col` |
| Multiple columns | `df[["a", "b"]]` |
| Row by label | `df.loc["TP53"]` |
| Cell by label | `df.loc["TP53", "treat_1"]` |
| Row by position | `df.iloc[0]` |
| Slice of rows | `df.iloc[2:5]` |
| Boolean mask | `df[df["log2fc"] > 1]` |
| Multiple conditions | `df[(df["p"] < 0.05) & (df["log2fc"].abs() > 1)]` |
| `.query` | `df.query("p < 0.05 and abs(log2fc) > 1")` |

### Add / drop / rename

| Task | Code |
|------|------|
| Add column | `df["new"] = df["a"] + df["b"]` |
| Drop column | `df.drop(columns=["x"])` |
| Drop row | `df.drop(index=["TP53"])` |
| Rename | `df.rename(columns={"old": "new"})` |
| Reset / set index | `df.reset_index()`, `df.set_index("gene")` |

### Group / merge / reshape

| Task | Code |
|------|------|
| Group + aggregate | `df.groupby("condition")["counts"].mean()` |
| Group + multi-agg | `df.groupby("g").agg({"a": "mean", "b": "sum"})` |
| Merge (inner) | `pd.merge(left, right, on="gene", validate="1:1")` |
| Merge (left) | `pd.merge(left, right, on="gene", how="left")` |
| Concat rows | `pd.concat([df1, df2], axis=0)` |
| Concat columns | `pd.concat([df1, df2], axis=1)` |
| Wide → long | `pd.melt(df, id_vars="gene", var_name="sample", value_name="count")` |
| Long → wide | `df.pivot(index="gene", columns="sample", values="count")` |
| Pivot with agg | `df.pivot_table(index="g", columns="s", values="v", aggfunc="mean")` |

### Missing data

| Task | Code |
|------|------|
| Detect | `df.isna()`, `df["c"].isna().sum()` |
| Drop rows w/ any NaN | `df.dropna()` |
| Drop rows where col is NaN | `df.dropna(subset=["c"])` |
| Fill | `df.fillna(0)`, `df["c"].fillna(df["c"].mean())` |

---

## 8. Matplotlib recipes

```python
import matplotlib.pyplot as plt
```

| Goal | Recipe |
|------|--------|
| Figure + Axes | `fig, ax = plt.subplots(figsize=(6, 4))` |
| Multi-panel | `fig, axes = plt.subplots(1, 3, figsize=(15, 4))` |
| Line plot | `ax.plot(x, y, label="...")` |
| Scatter | `ax.scatter(x, y, c=colors, s=sizes)` |
| Bar | `ax.bar(labels, values)` |
| Hist | `ax.hist(x, bins=30)` |
| Boxplot | `ax.boxplot([group1, group2], labels=["A","B"])` |
| Heatmap | `ax.imshow(M, cmap="viridis", aspect="auto")` |
| Title / labels | `ax.set_title(...)`, `ax.set_xlabel(...)`, `ax.set_ylabel(...)` |
| Legend | `ax.legend(loc="best")` |
| Axis limits | `ax.set_xlim(0, 10)`, `ax.set_ylim(...)` |
| Log scale | `ax.set_xscale("log")`, `ax.set_yscale("log")` |
| Reference line | `ax.axvline(1, ls="--", c="gray")`, `ax.axhline(...)` |
| Annotation | `ax.annotate("TP53", (x, y), fontsize=8)` |
| Tight layout | `fig.tight_layout()` |
| Save | `fig.savefig("out.png", dpi=200, bbox_inches="tight")` |
| Show (scripts) | `plt.show()` |

**Colormap choice**

| Data kind | Use | Avoid |
|-----------|-----|-------|
| Sequential (counts, depth) | `viridis`, `magma`, `cividis` | `jet`, `rainbow` |
| Diverging (log2 fold-change) | `RdBu_r`, `coolwarm` | sequential maps |
| Categorical | `tab10`, `Set2` | gradients |

---

## 9. Linear algebra primitives

| Concept | Formula | NumPy |
|---------|---------|-------|
| Vector length (L2 norm) | `‖v‖ = √Σ vᵢ²` | `np.linalg.norm(v)` |
| Dot product | `a·b = Σ aᵢ bᵢ` | `a @ b` |
| Cosine similarity | `(a·b) / (‖a‖ ‖b‖)` | `(a @ b) / (np.linalg.norm(a) * np.linalg.norm(b))` |
| Matrix multiply | `(C)ᵢⱼ = Σₖ Aᵢₖ Bₖⱼ` | `A @ B` |
| Shape rule | `(m, k) @ (k, n) → (m, n)` | inner dims must match |
| Transpose | `Aᵀᵢⱼ = Aⱼᵢ` | `A.T` |
| Identity | `Iᵢⱼ = 1 if i==j else 0` | `np.eye(n)` |
| SVD | `X = U Σ Vᵀ` | `U, S, Vt = np.linalg.svd(X, full_matrices=False)` |
| PCA via SVD (centered X) | scores = `U Σ`; loadings = `Vᵀ` | center → SVD → scores |

---

## 10. Statistics primitives

```python
from scipy import stats
```

### Descriptive

| Quantity | Formula | NumPy / Pandas |
|----------|---------|----------------|
| Mean | `μ = Σ xᵢ / n` | `X.mean()` |
| Population variance | `σ² = Σ (xᵢ − μ)² / n` | `X.var(ddof=0)` |
| Sample variance | `s² = Σ (xᵢ − μ̂)² / (n−1)` | `X.var(ddof=1)` ← Pandas default |
| Standard deviation | `√variance` | `X.std(ddof=1)` |
| Standard error of mean | `SE = σ / √n` | `X.std(ddof=1) / np.sqrt(len(X))` |
| Quantile | inverse CDF | `np.quantile(X, [0.25, 0.5, 0.75])` |
| Z-score | `(x − μ) / σ` | `(X - X.mean()) / X.std(ddof=1)` |

### Distributions (concept-level)

| Distribution | When to reach for it | Mean / Variance |
|--------------|----------------------|-----------------|
| Normal `N(μ, σ²)` | Continuous data, log-transformed counts | mean=μ, var=σ² |
| Poisson `Pois(λ)` | Count data, **technical noise only** | mean=λ, var=λ |
| Negative Binomial | Count data, **biological replicates** (over-dispersed) | mean=μ, var=μ + αμ² |

### Two-sample comparison

| Step | Formula | scipy |
|------|---------|-------|
| Welch's t-statistic | `t = (μ̂_A − μ̂_B) / √(s²_A/n_A + s²_B/n_B)` | `stats.ttest_ind(a, b, equal_var=False)` |
| Vectorized over rows | one t-test per row | `stats.ttest_ind(A, B, axis=1, equal_var=False)` |
| Mann–Whitney U (non-parametric) | rank-based | `stats.mannwhitneyu(a, b)` |

### Multiple testing correction

| Method | Rule | When to use |
|--------|------|-------------|
| Bonferroni | `p_adj = min(p · m, 1)` | Few tests (< 100), simplicity wins |
| Benjamini–Hochberg (FDR) | sort p, threshold `i/m · α` | Many tests, controls false discovery rate |

---

## 11. DE pipeline one-liner reference

The capstone pipeline (Session 12) in one column per step.

| Step | One-line code | Output |
|------|---------------|--------|
| 1. Load | `counts, gene_meta, sample_meta = load_counts_pandas()` | 3 DataFrames |
| 2. Sanity-check | `assert counts.shape == (12, 6)` | passes silently |
| 3. Library size | `lib = counts.sum(axis=0)` | Series, len 6 |
| 4. CPM | `cpm = counts.div(lib, axis=1) * 1e6` | DataFrame, 12×6 |
| 5. Per-group means | `m_c, m_t = cpm[ctrl].mean(axis=1), cpm[treat].mean(axis=1)` | 2 Series, len 12 |
| 6. log2 FC | `log2fc = np.log2((m_t + 1) / (m_c + 1))` | Series, len 12 |
| 7. Welch t-test | `t, p = stats.ttest_ind(np.log2(cpm[treat]+1), np.log2(cpm[ctrl]+1), axis=1, equal_var=False)` | 2 arrays, len 12 |
| 8. Bonferroni | `p_bonf = np.minimum(p * len(p), 1.0)` | array, len 12 |
| 9. Assemble | `res = pd.concat([log2fc.rename("log2fc"), pd.Series(p,index=cpm.index,name="p"), pd.Series(p_bonf,index=cpm.index,name="p_bonf")], axis=1)` | results DataFrame |
| 10. Rank | `res["hit"] = (res["p_bonf"] < 0.05) & (res["log2fc"].abs() >= 1)` | adds boolean col |
| 11. Plot volcano | `ax.scatter(res["log2fc"], -np.log10(res["p"]))` | the headline plot |

---

## 🔑 Final reminders

- When in doubt about shapes: `print(X.shape)`.
- When in doubt about types: `print(type(x), x.dtype if hasattr(x,"dtype") else "")`.
- When in doubt about a test: report **effect size + significance**, never one alone.
- When the result looks too good: check the pipeline before celebrating.

---

[⬅ Prev: Appendix C — Dataset Reference](appendix-c-rnaseq-dataset-reference.md) | [🏠 Home](../README.md) | [Next: README ➡](../README.md)
