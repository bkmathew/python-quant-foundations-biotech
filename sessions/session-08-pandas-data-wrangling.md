[← Previous: Session 07](session-07-pandas-foundations.md) | [Home](../README.md) | [Next → Session 09: Matplotlib & Visualization](session-09-matplotlib-visualization.md)

# Session 08 — Pandas Data Wrangling

> ⏱ **Estimated time:** ~100 min · **Prerequisites:** Session 07 · **Target word count:** ~2,900

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Filtering, sorting, and ranking](#-filtering-sorting-and-ranking)
4. [`groupby` — split, apply, combine](#-groupby--split-apply-combine)
5. [`merge` — joining tables](#-merge--joining-tables)
6. [Missing data — detect, drop, fill, impute](#-missing-data--detect-drop-fill-impute)
7. [Reshaping — `melt` and `pivot` in depth](#-reshaping--melt-and-pivot-in-depth)
8. [Worked example — the full DE-prep pipeline](#-worked-example--the-full-de-prep-pipeline)
9. [Biotech application](#-biotech-application)
10. [Common pitfalls](#-common-pitfalls)
11. [Practice exercises](#-practice-exercises)
12. [Solutions](#-solutions)
13. [Key takeaways](#-key-takeaways)
14. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

The headline question of a differential-expression analysis — *"which genes change between control and treated?"* — is, mechanically, a `groupby` followed by a `merge` and a per-row arithmetic step. Real datasets also arrive with missing values, in inconvenient shapes, and with metadata in separate files. The fraction of analysis time spent on these data-wrangling moves is famously high (often quoted as 80%), and the proportion of bugs they cause is higher still.

Session 07 gave you tidy DataFrames. This session gives you the verbs that turn them into an answer: filter, group, merge, fill, reshape. Once these are reflexes, the path from raw input to a ranked candidate list is a few dozen lines.

---

## 🎯 Learning objectives

1. Filter, sort, and rank rows by column values and computed conditions.
2. Use `groupby` to split rows into groups and aggregate per group.
3. Merge / join two DataFrames on shared keys, choosing the right `how`.
4. Detect, drop, fill, and impute missing values.
5. Reshape between wide and long form with `melt` and `pivot` / `pivot_table`.
6. Assemble the full preparation pipeline that feeds the rest of the model.

---

## 🔎 Filtering, sorting, and ranking

Three closely related verbs.

```python
import pandas as pd

# (counts_df, gene_meta, sample_meta defined as in Session 07)

# filter
hits = counts_df[counts_df["treat_1"] > 500]              # rows where treat_1 > 500
hits = counts_df.query("treat_1 > 500 and ctrl_1 > 100")  # readable alternative

# sort
counts_df.sort_values("treat_1", ascending=False)         # whole DF, by one col
counts_df.sort_values(["treat_1","treat_2"], ascending=[False, True])

# rank
counts_df["treat_1"].rank(ascending=False)                # ranks 1, 2, 3, ...
counts_df.nlargest(3, "treat_1")                          # top 3 rows directly
counts_df.nsmallest(3, "treat_1")
```

> 📘 **`.query`.** A string-based filter expression. Easier on the eyes than long boolean chains, and column names appear unquoted. Variables from the surrounding scope work with `@` syntax: `df.query("treat_1 > @threshold")`.

`nlargest` / `nsmallest` are simpler and faster than `sort_values().head(k)` when you only need the top few rows.

---

## 🧮 `groupby` — split, apply, combine

A `groupby` partitions the rows of a DataFrame by one or more columns, then applies an aggregation per group, then combines the results back into one DataFrame. This is *the* core operation for any per-condition summary.

```python
long_df = pd.DataFrame({
    "gene":      ["TP53","TP53","TP53","TP53","BCL2","BCL2","BCL2","BCL2"],
    "condition": ["control","control","treated","treated",
                  "control","control","treated","treated"],
    "count":     [310, 320, 980, 1020, 605, 590, 220, 240],
})

long_df.groupby("condition")["count"].mean()
# control    456.25
# treated    615.00
```

> 📘 **Split–apply–combine.** `groupby` *splits* rows by the key, *applies* a function (mean, sum, custom) to each subset, and *combines* the per-group results into one indexed DataFrame or Series.

Group by more than one column to get nested groups:

```python
long_df.groupby(["gene","condition"])["count"].mean()
# gene  condition
# BCL2  control      597.5
#       treated      230.0
# TP53  control      315.0
#       treated     1000.0
```

The result has a **MultiIndex** (two levels of row labels). `.reset_index()` flattens it back into ordinary columns. Use `as_index=False` directly on `groupby` to skip the multi-index altogether.

Apply multiple aggregations at once with `.agg`:

```python
long_df.groupby("condition")["count"].agg(["mean","std","count"])
# different aggregations per column:
# long_df.groupby("condition").agg({"count": ["mean","std"]})
```

Common per-group operations: `mean`, `sum`, `median`, `std`, `var`, `min`, `max`, `count`, `nunique`, `first`, `last`, plus anything you write yourself via `.apply(func)`.

---

## 🔗 `merge` — joining tables

`pd.merge(left, right, on=...)` joins two DataFrames on shared key columns — the SQL `JOIN`.

```python
gene_meta_flat   = gene_meta.reset_index()        # bring gene_id back as a column
sample_meta_flat = sample_meta.reset_index()

merged = (long_df_with_ids                         # long_df with gene_id and sample_id
          .merge(gene_meta_flat,    on="gene_id")
          .merge(sample_meta_flat,  on="sample_id"))
```

The `how` parameter chooses what to do with unmatched rows:

| `how` | Keep rows that match in… |
|-------|--------------------------|
| `"inner"` (default) | **both** sides |
| `"left"` | the **left** side; NaN where right is missing |
| `"right"` | the **right** side; NaN where left is missing |
| `"outer"` | **either** side; NaN where the other is missing |

A pure-index join — when both DataFrames already share an index — is shorter with `.join`:

```python
counts_df.join(gene_meta)        # both indexed by gene_id; result has both column sets
```

> ⚠️ **Inner join silently drops rows.** If 200 of your 12,000 genes are missing from the annotation table, an inner join shrinks the result by 200 — quietly. Always check `len(left)`, `len(right)`, `len(merged)`. If they should match, assert it.

`validate="one_to_one"` (or `"one_to_many"`, etc.) makes Pandas check the cardinality of the join and raise if violated. Cheap insurance.

---

## 🕳 Missing data — detect, drop, fill, impute

The Pandas representation of "missing" is the `NaN` ("not-a-number") float — `np.nan`. Detect, then decide.

```python
import numpy as np

dirty = counts_df.copy()
dirty.iloc[4, 1] = np.nan                # zap TP53's ctrl_2 value

dirty.isna().sum()           # per-column count of missing
dirty.isna().sum(axis=1)     # per-row count of missing
dirty.isna().any().any()     # any missing anywhere? -> True
```

Three responses, in increasing sophistication:

```python
# 1) drop rows with any missing
dirty.dropna()                            # any NaN -> drop
dirty.dropna(subset=["ctrl_2"])           # only drop if ctrl_2 is NaN
dirty.dropna(thresh=5)                    # keep rows with at least 5 non-NaN values

# 2) fill with a constant
dirty.fillna(0)

# 3) impute — fill with a computed value
row_means = dirty.mean(axis=1)            # per-gene mean across all samples
filled    = dirty.apply(lambda col: col.fillna(row_means), axis=0)
```

For one-off cells, the row-mean impute used above is a reasonable, defensible default. For larger gaps you would reach for proper imputation methods (k-nearest neighbours, model-based) — out of scope here but the choice should always be documented.

> ⚠️ **`NaN` is a float.** A column with even one `NaN` becomes `float`, even if it should be integer counts. Pandas 1.0+ has a true nullable `Int64` dtype (note the capital I) that preserves integerness — useful for count data.

Aggregations skip NaN by default (`skipna=True`); `mean`, `sum`, etc. compute over the non-missing values. Be aware that `sum` of an all-NaN group returns `0`, not `NaN` — sometimes surprising.

---

## 🔄 Reshaping — `melt` and `pivot` in depth

The transformation between wide and long is so frequent it deserves a session of its own.

### `melt` — wide → long

```python
long_df = counts_df.reset_index().melt(
    id_vars=["gene_id"],            # columns to keep as identifiers
    var_name="sample_id",           # new column for the old column names
    value_name="count",             # new column for the values
)
# (72, 3): one row per (gene, sample)
```

### `pivot` — long → wide (no aggregation)

```python
wide = long_df.pivot(index="gene_id", columns="sample_id", values="count")
```

`pivot` fails if `(index, columns)` pairs are not unique — it does not know which value to keep. If duplicates can exist (e.g., multiple replicates collapsed into one cell), use `pivot_table`.

### `pivot_table` — long → wide (with aggregation)

```python
table = long_df_with_condition.pivot_table(
    index="gene_id",
    columns="condition",            # creates "control" and "treated" columns
    values="count",
    aggfunc="mean",                 # how to combine multiple values
)
table["fold_change"] = table["treated"] / table["control"]
```

This is the single most useful idiom of the session — go from a long event-list of counts to a gene × condition mean table in one call, then add derived columns.

| Use case | Verb |
|----------|------|
| Reorganize for plotting / stats libraries | `melt` (long) |
| Build a gene × sample matrix | `pivot` (wide) |
| Build a gene × condition aggregate | `pivot_table` |
| Promote one level of a MultiIndex to columns | `unstack` |
| Push one level of columns into the index | `stack` |

---

## 🧪 Worked example — the full DE-prep pipeline

The Session 07 three-table layout, taken end-to-end through wrangling. This is the body of the Session 12 capstone pipeline.

```python
import pandas as pd
import numpy as np

# (counts_df, gene_meta, sample_meta from Session 07)

# 0) inject one missing value so the pipeline exercises imputation
dirty = counts_df.copy().astype(float)
dirty.iloc[4, 1] = np.nan                          # TP53 ctrl_2 disappeared

# 1) detect & impute with per-gene mean
gene_means = dirty.mean(axis=1)                    # skips NaN
dirty = dirty.apply(lambda col: col.fillna(gene_means), axis=0)

# 2) wide -> long, with metadata attached
long_df = (dirty.reset_index()
                .melt(id_vars="gene_id",
                      var_name="sample_id",
                      value_name="count")
                .merge(gene_meta.reset_index(),  on="gene_id",  validate="many_to_one")
                .merge(sample_meta.reset_index(), on="sample_id", validate="many_to_one"))

# 3) per-(gene, condition) mean
agg = (long_df
       .groupby(["gene_id","symbol","condition"], as_index=False)["count"]
       .mean()
       .rename(columns={"count": "mean_count"}))

# 4) back to wide for the comparison
table = (agg.pivot_table(index=["gene_id","symbol"],
                         columns="condition",
                         values="mean_count")
            .reset_index())
table.columns.name = None                          # clean up

table["fold_change"] = table["treated"] / table["control"]
table["log2_fc"]     = np.log2((table["treated"] + 1) / (table["control"] + 1))

# 5) rank
candidates = table.reindex(columns=["symbol","control","treated",
                                    "fold_change","log2_fc"])
print(candidates.sort_values("log2_fc", ascending=False).head(5))
print(candidates.sort_values("log2_fc").head(5))
```

*Expected:* the top of the descending list is `TP53`, `CDKN1A`, `BAX`, `VEGFA`; the bottom (most-down) is `BCL2`, `MYC`, `MKI67`. The housekeeping genes sit near `log2_fc = 0`.

That is the data-prep half of a differential-expression pipeline. Sessions 09–11 add visualization, geometry, and statistical interpretation; Session 12 wraps the whole thing.

---

## ⚡ Biotech application

The `validate="many_to_one"` flag in the merges above is more useful than it looks. It encodes a *contract*: every row in `long_df` must match exactly one row in `gene_meta` (each gene appears once in the annotation). If the contract breaks — say a future annotation file accidentally lists TP53 twice — the script fails loudly *at the merge*, not silently with a doubled gene downstream. Document contracts at the boundaries; the pipeline becomes auditable for free.

---

## ⚠️ Common pitfalls

> ⚠️ **`groupby(...)` is lazy.** It returns a `DataFrameGroupBy` object, not a DataFrame. You need an aggregation method (`.mean()`, `.agg(...)`, `.apply(...)`) to get rows back.

> ⚠️ **Inner join shrinks results silently.** Print `len()` before and after. Use `validate=` when the cardinality is known.

> ⚠️ **`NaN` flips integer columns to float.** Use `Int64` (capital I) if you need nullable integer counts.

> ⚠️ **`sum` of all-NaN is 0, not NaN.** `sum([])` is also 0. Surprising in group sums where a group is entirely missing.

> ⚠️ **`pivot` raises on duplicates; `pivot_table` aggregates them.** Pick the one that matches your data's uniqueness.

> ⚠️ **Chained indexing.** `df[df["x"] > 0]["y"] = 1` is unreliable. Use `df.loc[df["x"] > 0, "y"] = 1`.

---

## ✍ Practice exercises

Use the three DataFrames built in the Session 07 worked example. Solutions follow.

1. **(easy)** Build the long-format DataFrame (`gene_id`, `sample_id`, `count`) and use `nlargest(5, "count")` to show the five largest cells in the matrix.
2. **(easy)** Inject `np.nan` into `counts_df.iloc[4, 1]` (TP53, ctrl_2) on a copy. Print the per-column `isna().sum()` and the total missing count.
3. **(medium)** Long-form merge: attach `gene_meta["symbol"]` and `sample_meta["condition"]` to the long DataFrame. Group by `(symbol, condition)` and compute the mean count. The result should have 24 rows.
4. **(medium-hard)** Reshape the per-(symbol, condition) means with `pivot_table` so that `symbol` is the row index and `condition` becomes the columns. Add a `fold_change = treated / control` column. Print the top 3 symbols by `fold_change`.
5. **(harder)** Same gene × condition table, but compute means **per batch** before averaging across batches (i.e., group by `(symbol, condition, batch)` first, then by `(symbol, condition)`). For TP53 only, print the per-batch table.

---

### 🔓 Solutions

```python
import pandas as pd
import numpy as np

# 1.
long_df = (counts_df.reset_index()
                    .melt(id_vars="gene_id",
                          var_name="sample_id",
                          value_name="count"))
print(long_df.nlargest(5, "count"))

# 2.
dirty = counts_df.copy().astype(float)
dirty.iloc[4, 1] = np.nan
print(dirty.isna().sum())              # per-column counts
print(int(dirty.isna().sum().sum()))   # total missing -> 1

# 3.
long_full = (long_df
             .merge(gene_meta.reset_index()[["gene_id","symbol"]], on="gene_id")
             .merge(sample_meta.reset_index()[["sample_id","condition","batch"]],
                    on="sample_id"))

mean_tbl = (long_full.groupby(["symbol","condition"], as_index=False)["count"]
                     .mean()
                     .rename(columns={"count":"mean_count"}))
print(mean_tbl.shape)        # (24, 3)

# 4.
wide = mean_tbl.pivot(index="symbol", columns="condition", values="mean_count")
wide["fold_change"] = wide["treated"] / wide["control"]
print(wide["fold_change"].nlargest(3))
# CDKN1A   ~4.79
# TP53     ~3.20
# BAX      ~2.21

# 5.
batch_means = (long_full.groupby(["symbol","condition","batch"], as_index=False)["count"]
                        .mean())
print(batch_means.query("symbol == 'TP53'"))
# six rows: TP53 × {control,treated} × {A,B}
```

`validate="many_to_one"` on the merges above would have failed loudly if any gene or sample was missing from its metadata — worth adding to production code.

---

## 🔑 Key takeaways

- `query` and boolean masks both filter; pick whichever reads better in context.
- `groupby(keys).agg(...)` is the engine of every per-group summary in the analysis.
- `merge(..., how=, on=, validate=)` joins tables; `validate=` catches cardinality bugs early.
- Missing data is a NaN-shaped float; detect, drop, fill, or impute deliberately and document the choice.
- `melt` (wide → long) reshapes for groupby / plotting; `pivot_table` (long → wide) builds gene × condition tables in one call.
- The full DE-prep pipeline — impute → melt → merge → groupby → pivot → derive — fits in a single screen.

---

## ➡️ Looking ahead

Session 09 moves from numbers to pictures: **Matplotlib** plots of the same tables you just wrangled — distributions per gene, a heatmap of the normalized matrix, and a volcano-style scatter of the fold-change candidate list.

---

[← Previous: Session 07](session-07-pandas-foundations.md) | [Home](../README.md) | [Next → Session 09: Matplotlib & Visualization](session-09-matplotlib-visualization.md)
