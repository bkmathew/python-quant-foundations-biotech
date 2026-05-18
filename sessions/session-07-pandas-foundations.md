[← Previous: Session 06](session-06-numpy-broadcasting-and-vectorization.md) | [Home](../README.md) | [Next → Session 08: Pandas Data Wrangling](session-08-pandas-data-wrangling.md)

# Session 07 — Pandas Foundations

> ⏱ **Estimated time:** ~100 min · **Prerequisites:** Sessions 05–06 · **Target word count:** ~2,800

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Series — a labelled 1-D array](#-series--a-labelled-1-d-array)
4. [DataFrame — a labelled 2-D table](#-dataframe--a-labelled-2-d-table)
5. [Reading and writing CSV/TSV](#-reading-and-writing-csvtsv)
6. [Inspecting a DataFrame](#-inspecting-a-dataframe)
7. [Selection — `[]`, `.loc`, `.iloc`, boolean masks](#-selection-loc-iloc-boolean-masks)
8. [Adding, renaming, dropping columns](#-adding-renaming-dropping-columns)
9. [Index manipulation — `set_index`, `reset_index`](#-index-manipulation--set_index-reset_index)
10. [Wide vs. long — a first look](#-wide-vs-long--a-first-look)
11. [Worked example — three tidy DataFrames for the experiment](#-worked-example--three-tidy-dataframes-for-the-experiment)
12. [Biotech application](#-biotech-application)
13. [Common pitfalls](#-common-pitfalls)
14. [Practice exercises](#-practice-exercises)
15. [Solutions](#-solutions)
16. [Key takeaways](#-key-takeaways)
17. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

NumPy gives you fast arithmetic on a count matrix. What it does *not* give you is *labels*. Up to now we have been juggling three parallel arrays — `counts`, `symbols`, `is_treat` — and trusting their order never drifts. Add gene metadata (role, pathway), sample metadata (batch, donor, library prep date) and a few more parallel arrays and the bookkeeping becomes a bigger source of bugs than the science.

**Pandas** wraps NumPy arrays with *labels on both axes* and a small library of table-shaped operations. A `DataFrame` is a labelled count matrix; another `DataFrame` is the sample metadata; a third is the gene metadata. You can look up a value by gene symbol and sample ID directly — `df.loc["TP53", "treat_1"]` instead of `counts[4, 3]`. The model becomes a small number of well-named tables and a flow of operations between them.

---

## 🎯 Learning objectives

1. Create and inspect `Series` and `DataFrame` objects.
2. Read and write CSV/TSV files, preserving dtypes and the row index.
3. Select rows and columns with `[]`, `.loc`, `.iloc`, and boolean masks.
4. Add, rename, and drop columns; set and reset the index.
5. Hold the count matrix and its metadata as three tidy DataFrames.

---

## 📊 Series — a labelled 1-D array

A **Series** is a 1-D array with an associated **Index** — a labelled NumPy array, essentially.

```python
import pandas as pd

tp53 = pd.Series([320, 305, 315, 980, 1020, 1005],
                 index=["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"],
                 name="TP53")
tp53["treat_1"]        # 980
tp53.mean()            # 657.5
tp53[tp53 > 500]       # boolean mask, returns the treated values with their labels
```

> 📘 **Index.** The labels for a Pandas object's entries. By default it is a `RangeIndex(0..n-1)`; you can swap it for any hashable values — sample IDs, gene IDs, dates.

`tp53.values` returns the underlying NumPy array; `tp53.index` returns the Index. Conceptually, `Series = ndarray + Index`.

---

## 🗃 DataFrame — a labelled 2-D table

A **DataFrame** is a dict-like collection of Series that share the same row index. Each column is a Series; you can think of the DataFrame as a labelled 2-D array where rows have one set of labels (the index) and columns have another.

```python
import pandas as pd

counts_df = pd.DataFrame(
    {
        "ctrl_1":  [2510, 1810, 320, 605],
        "ctrl_2":  [2480, 1790, 305, 590],
        "ctrl_3":  [2530, 1825, 315, 620],
        "treat_1": [2495, 1805, 980, 220],
        "treat_2": [2515, 1780, 1020, 240],
        "treat_3": [2470, 1820, 1005, 210],
    },
    index=pd.Index(["ACTB", "GAPDH", "TP53", "BCL2"], name="symbol"),
)
counts_df.shape       # (4, 6)
counts_df.dtypes      # all int64
```

`counts_df["treat_1"]` returns a Series of length 4 (one value per gene). `counts_df.loc["TP53"]` returns a Series of length 6 (one value per sample). The two access patterns — column lookup and row lookup — are equally natural, and that is the entire point.

---

## 📥 Reading and writing CSV/TSV

The most common entry point. Our dataset's full CSV form is in `data/rnaseq_counts.md`; here we load it from an in-memory string for self-containedness.

```python
from io import StringIO

csv_data = """gene_id,symbol,ctrl_1,ctrl_2,ctrl_3,treat_1,treat_2,treat_3
ENSG00000075624,ACTB,2510,2480,2530,2495,2515,2470
ENSG00000111640,GAPDH,1810,1790,1825,1805,1780,1820
ENSG00000141510,TP53,320,305,315,980,1020,1005
ENSG00000171791,BCL2,605,590,620,220,240,210
"""

counts_df = pd.read_csv(StringIO(csv_data))
# columns: gene_id, symbol, ctrl_1..treat_3
counts_df.to_csv("counts.csv", index=False)    # write back
```

A few flags you will use constantly:

| Flag | Effect |
|------|--------|
| `sep="\t"` | TSV instead of CSV |
| `index_col="gene_id"` | use the named column as the row index |
| `dtype={"ctrl_1": int}` | force a column's dtype |
| `usecols=[...]` | read only these columns (memory) |
| `na_values=["NA", "?"]` | extra strings to treat as missing |

`pd.read_csv` is forgiving by default and aggressive about type inference. When something looks wrong (a numeric column shows up as `object`), check for stray spaces or non-numeric tokens.

---

## 🔍 Inspecting a DataFrame

| Call | What it shows |
|------|---------------|
| `df.head(n=5)` | first n rows |
| `df.tail()` | last rows |
| `df.shape` | `(n_rows, n_cols)` |
| `df.columns` | column labels |
| `df.index` | row labels |
| `df.dtypes` | per-column dtypes |
| `df.info()` | shape, dtypes, memory, non-null counts |
| `df.describe()` | numeric summary stats per column |

Always run `df.info()` first on a freshly loaded file. If a column you expected to be numeric shows up as `object`, you have data-quality work to do before any modelling.

---

## 🎯 Selection — `[]`, `.loc`, `.iloc`, boolean masks

Pandas has three selection primitives. Learn them once and the rest is composition.

### `[]` — quick column access

```python
counts_df["treat_1"]            # one column -> Series
counts_df[["ctrl_1","treat_1"]] # multiple columns -> DataFrame
```

For rows, `[]` is *slice-only* and slightly ambiguous; prefer `.loc` / `.iloc` for clarity.

### `.loc` — label-based

```python
counts_df.loc["TP53"]                   # row by label
counts_df.loc["TP53", "treat_1"]        # single cell
counts_df.loc[["TP53","BCL2"], ["ctrl_1","treat_1"]]
counts_df.loc["TP53":"BCL2"]            # label slicing — INCLUSIVE on both ends
```

> ⚠️ **Label slices are inclusive.** Unlike Python and NumPy slices, `df.loc["TP53":"BCL2"]` includes BCL2.

### `.iloc` — integer-position-based

```python
counts_df.iloc[0]                       # first row
counts_df.iloc[0:2, 2:5]                # rows 0–1, cols 2–4   — exclusive, as expected
```

### Boolean masks

```python
treated_high = counts_df["treat_1"] > 500
counts_df.loc[treated_high]             # all rows where treat_1 > 500
counts_df.loc[(counts_df["treat_1"] > 500) & (counts_df["treat_2"] > 500)]
```

Parenthesize each side of `&` / `|`, same as NumPy. The mask is matched to the DataFrame **by index**, not by position — a critical fact that prevents many subtle bugs.

> 📘 **`.loc` vs `.iloc`.** `.loc` reads labels; `.iloc` reads integer positions. Mixing them — `df.loc[0]` when the index is gene symbols — usually fails noisily. When in doubt, prefer `.loc`; integer positions only when the index has no meaning.

---

## ➕ Adding, renaming, dropping columns

```python
# add a derived column
counts_df["lib_total"] = counts_df.iloc[:, 1:].sum(axis=1)   # sum sample columns

# rename
counts_df = counts_df.rename(columns={"symbol": "gene_symbol"})

# drop
counts_df = counts_df.drop(columns=["lib_total"])
counts_df = counts_df.drop(index="BCL2")
```

`rename` and `drop` return a *new* DataFrame by default; assign the result back. There is also an `inplace=True` option, but modern Pandas practice prefers returning new frames — easier to follow, no hidden mutation.

---

## 🪪 Index manipulation — `set_index`, `reset_index`

The choice of index matters enormously for performance and clarity. The two operations to know:

```python
counts_df.set_index("gene_id")          # promote a column to the row index
counts_df.reset_index()                 # demote the index back to a column
counts_df.set_index(["gene_id","symbol"])   # multi-index (two levels of row labels)
```

A well-chosen index turns `df[df["gene_id"] == "ENSG...0141510"]` (a full scan) into `df.loc["ENSG...0141510"]` (a hash lookup) — both faster and more readable.

`df.reindex(new_index)` is different: it returns a DataFrame whose rows are aligned to `new_index`, inserting NaN where labels are missing. Useful for forcing two frames into the same row order before any element-wise operation.

---

## 🔄 Wide vs. long — a first look

Our `counts_df` is in **wide** form — one column per sample. The same data in **long** form has one row per (gene, sample) pair, with a single `count` column.

```python
long_df = counts_df.melt(
    id_vars=["gene_id","symbol"],
    var_name="sample_id",
    value_name="count",
)
long_df.shape      # (4 genes × 6 samples) = (24, 4)
```

Each shape is convenient for different operations: wide is closer to how a count matrix looks on paper; long is what most plotting and statistical libraries prefer. Session 08 lives in this territory.

---

## 🧪 Worked example — three tidy DataFrames for the experiment

The clean way to hold the experiment in Pandas is three small tables, each with a meaningful index:

```python
import pandas as pd
import numpy as np

# 1) counts: rows = genes (indexed by gene_id), cols = samples
gene_ids = ["ENSG00000075624","ENSG00000111640","ENSG00000166710","ENSG00000167658",
            "ENSG00000141510","ENSG00000124762","ENSG00000087088","ENSG00000112715",
            "ENSG00000171791","ENSG00000148773","ENSG00000136997","ENSG00000136244"]
symbols  = ["ACTB","GAPDH","B2M","RPL13","TP53","CDKN1A",
            "BAX","VEGFA","BCL2","MKI67","MYC","IL6"]
samples  = ["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"]
counts   = np.array([
    [2510,2480,2530,2495,2515,2470], [1810,1790,1825,1805,1780,1820],
    [1490,1505,1480,1495,1510,1485], [2210,2195,2225,2200,2215,2190],
    [ 320, 305, 315, 980,1020,1005], [ 145, 160, 150, 720, 745, 690],
    [ 280, 295, 270, 610, 595, 640], [ 410, 425, 395, 780, 760, 815],
    [ 605, 590, 620, 220, 240, 210], [1850,1900,1820, 560, 580, 545],
    [1420,1395,1450, 480, 510, 495], [  95, 110,  88, 130, 105, 145],
])

counts_df = pd.DataFrame(counts, index=pd.Index(gene_ids, name="gene_id"),
                                 columns=samples)

# 2) gene metadata: rows = genes (same index as counts)
gene_meta = pd.DataFrame({
    "symbol": symbols,
    "role":   ["housekeeping"]*4 + ["dna_damage","cell_cycle_arrest","apoptosis",
                                    "stress_response","anti_apoptotic",
                                    "proliferation","proliferation","cytokine"],
}, index=pd.Index(gene_ids, name="gene_id"))

# 3) sample metadata: rows = samples (indexed by sample_id)
sample_meta = pd.DataFrame({
    "condition": ["control"]*3 + ["treated"]*3,
    "replicate": [1,2,3,1,2,3],
    "batch":     ["A","A","B","A","B","B"],
}, index=pd.Index(samples, name="sample_id"))
```

Now look at how natural the questions become:

```python
counts_df.loc["ENSG00000141510"]          # TP53 row, Series of 6
counts_df.loc[:, sample_meta["condition"] == "treated"].mean(axis=1)
gene_meta.loc[gene_meta["role"] == "proliferation"]
```

The third line is the kind of question that would have required parallel-array gymnastics in pure NumPy: *"give me the metadata rows where role is proliferation"*. Here it is six words.

---

## ⚡ Biotech application

Three tables — counts, gene metadata, sample metadata — sharing labels is the standard layout used by Bioconductor's `SummarizedExperiment` and Python's `AnnData` (the spine of single-cell analysis). The Pandas version above is a faithful, smaller cousin. Treat it as the in-memory schema your research model loads into and operates on. When you eventually wrap it as `Experiment` (Session 04's class), those three frames are the natural attributes.

---

## ⚠️ Common pitfalls

> ⚠️ **`.loc` slices are inclusive.** `df.loc["A":"D"]` includes `D`. NumPy and pure Python slices are exclusive.

> ⚠️ **`SettingWithCopyWarning`.** `df[df["x"] > 0]["y"] = 1` does not reliably modify `df`. Use `df.loc[df["x"] > 0, "y"] = 1`.

> ⚠️ **Boolean masks align by index.** If the mask comes from a different DataFrame, mismatched indices yield NaN rows. Reset or reindex before combining.

> ⚠️ **A column that should be numeric showing up as `object`.** Almost always means stray spaces, a stray non-numeric token, or a column-mix during CSV import. Run `df.info()` and `df[col].unique()` to diagnose.

> ⚠️ **Implicit copy vs. view.** Pandas does not always tell you whether a selection is a view or a copy. When in doubt, assign with `.copy()`.

---

## ✍ Practice exercises

Use the three DataFrames from the worked example. Solutions follow.

1. **(easy)** Build a `Series` of TP53's six counts with the sample IDs as the index. Print its mean.
2. **(easy)** From `counts_df`, print `shape`, `dtypes`, and the first three rows (`head(3)`).
3. **(medium)** Using `gene_meta` joined logically with `counts_df` (same index), retrieve the rows of `counts_df` whose role is `"proliferation"`. Hint: build a mask from `gene_meta["role"]`.
4. **(medium-hard)** Add a derived column `lib_size` to `sample_meta` containing each sample's total reads (sum of `counts_df`'s column). Then filter `sample_meta` to `condition == "treated"` and print only `sample_id` (the index) and `lib_size`.
5. **(harder)** Convert `counts_df` to a long-format DataFrame `long_df` with columns `gene_id`, `sample_id`, `count`. Verify `long_df.shape == (72, 3)`. Then merge `gene_meta["symbol"]` and `sample_meta["condition"]` onto it so each row carries the gene symbol and the sample's condition.

---

### 🔓 Solutions

```python
import pandas as pd

# 1.
tp53 = pd.Series(counts_df.loc["ENSG00000141510"].values,
                 index=counts_df.columns, name="TP53")
print(tp53.mean())                    # 657.5

# 2.
print(counts_df.shape)                # (12, 6)
print(counts_df.dtypes)               # all int64
print(counts_df.head(3))

# 3.
prolif_mask = gene_meta["role"] == "proliferation"
counts_df.loc[prolif_mask]            # rows for MKI67 and MYC

# 4.
sample_meta = sample_meta.copy()
sample_meta["lib_size"] = counts_df.sum(axis=0)   # aligns by sample_id labels
treated_libs = sample_meta.loc[sample_meta["condition"] == "treated", ["lib_size"]]
print(treated_libs)

# 5.
long_df = (counts_df
           .reset_index()
           .melt(id_vars="gene_id", var_name="sample_id", value_name="count"))
print(long_df.shape)                  # (72, 3)

long_df = long_df.merge(gene_meta[["symbol"]].reset_index(), on="gene_id")
long_df = long_df.merge(sample_meta[["condition"]].reset_index(), on="sample_id")
print(long_df.head())
# gene_id          sample_id  count  symbol  condition
# ENSG00000075624  ctrl_1     2510   ACTB    control
# ...
```

`pd.merge(left, right, on="col")` is the SQL-style join we will use heavily in Session 08.

---

## 🔑 Key takeaways

- A `Series` is a labelled 1-D array; a `DataFrame` is a dict of Series sharing one row index.
- Pandas' three selection primitives — `[]`, `.loc`, `.iloc`, plus boolean masks — cover every access pattern. Prefer `.loc` when in doubt.
- `.loc` slices are **inclusive**; `.iloc` slices are **exclusive**. This single asymmetry causes most slicing bugs.
- The experiment fits naturally as three tables — counts, gene metadata, sample metadata — sharing labels via the index.
- A meaningful index turns linear scans into hash lookups *and* makes code easier to read.
- Wide and long formats are different shapes for the same data; `melt` converts wide → long.

---

## ➡️ Looking ahead

Session 08 stays in Pandas and goes operational: `groupby` over conditions, `merge` across the three tables, missing-data handling, and the wide↔long reshapes — the everyday data-wrangling moves a research pipeline lives or dies by.

---

[← Previous: Session 06](session-06-numpy-broadcasting-and-vectorization.md) | [Home](../README.md) | [Next → Session 08: Pandas Data Wrangling](session-08-pandas-data-wrangling.md)
