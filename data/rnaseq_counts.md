[← Home](../README.md) | [Next → Session 01: Python Setup & Basics](../sessions/session-01-python-setup-and-basics.md)

# 🧪 The Recurring Dataset — Simulated RNA-seq Counts

This file defines the **single dataset used in every session of this guide**. Whenever an example, a code snippet, or an exercise references "the count matrix", "our experiment", "the control samples", or "the treated samples", *this* is what is meant. The dataset is small enough to fit in this page and reproducible without downloading anything.

---

## 📑 Contents

1. [Why this dataset](#-why-this-dataset)
2. [The biological story](#-the-biological-story)
3. [Schema at a glance](#-schema-at-a-glance)
4. [The count matrix](#-the-count-matrix)
5. [Gene metadata](#-gene-metadata)
6. [Sample metadata](#-sample-metadata)
7. [How to load it (three flavours)](#-how-to-load-it-three-flavours)
8. [Notes on simulation, scale, and integrity](#-notes-on-simulation-scale-and-integrity)
9. [How each session uses it](#-how-each-session-uses-it)

---

## 📘 Why this dataset

Real RNA-seq projects produce a **count matrix**: a table whose rows are genes and whose columns are samples, with each cell holding the number of sequencing reads assigned to that gene in that sample. Almost every quantitative biotech-modeling task — normalization, differential expression, dimensionality reduction, statistical testing — operates on a count matrix or something derived from it.

> 📘 **Count matrix.** A 2-D table where row *i*, column *j* holds the number of sequencing reads attributed to gene *i* in sample *j*. Counts are non-negative integers and span several orders of magnitude across genes.

This guide uses a **simulated** count matrix — small (12 genes × 6 samples), realistic in shape, deterministic in values — so that:

- every example is fully reproducible without downloading external files,
- you can do the arithmetic by hand when needed,
- the same numbers appear in Session 02 (data structures), Session 05 (NumPy), Session 08 (Pandas wrangling), and the Session 12 capstone, so concepts compound instead of resetting.

---

## 🧬 The biological story

The experiment is a **two-condition cell-culture study**:

- **control** — cells grown in standard medium.
- **treated** — the same cell line exposed to a DNA-damaging agent (think a chemotherapy compound).

Three biological replicates per condition (6 samples total). Each sample was sequenced and reads were mapped to 12 genes selected to span several biological roles:

| Role | Expected behaviour under treatment |
|------|-----------------------------------|
| Housekeeping (ACTB, GAPDH, B2M, RPL13) | Stable — used as reference |
| DNA-damage / apoptosis (TP53, CDKN1A, BAX) | Up |
| Stress / angiogenesis (VEGFA) | Mildly up |
| Proliferation (BCL2, MKI67, MYC) | Down |
| Variable cytokine (IL6) | Noisy — no clean direction |

That last "noisy" gene is deliberate — Session 11 will use it to discuss replicate variation and false signal.

⚡ **Biotech relevance.** This pattern — apoptotic / cell-cycle arrest genes up, proliferation genes down — is what you would *expect* from a working cytotoxic treatment in a tumour cell line. A research model that fails to recover this pattern from the data is broken.

---

## 🗂️ Schema at a glance

| Aspect | Value |
|--------|-------|
| Genes (rows) | 12 |
| Samples (columns) | 6 |
| Conditions | `control` (3 reps), `treated` (3 reps) |
| Count type | non-negative integers (raw reads) |
| Magnitude | ~80 to ~2,500 reads per cell |
| Missing values | none in the canonical version |
| Sample-naming convention | `ctrl_1..3`, `treat_1..3` |

---

## 🔢 The count matrix

This is **the authoritative table**. Every other representation in this file derives from it.

| gene_id | symbol | ctrl_1 | ctrl_2 | ctrl_3 | treat_1 | treat_2 | treat_3 |
|---------|--------|-------:|-------:|-------:|--------:|--------:|--------:|
| ENSG00000075624 | ACTB    | 2510 | 2480 | 2530 | 2495 | 2515 | 2470 |
| ENSG00000111640 | GAPDH   | 1810 | 1790 | 1825 | 1805 | 1780 | 1820 |
| ENSG00000166710 | B2M     | 1490 | 1505 | 1480 | 1495 | 1510 | 1485 |
| ENSG00000167658 | RPL13   | 2210 | 2195 | 2225 | 2200 | 2215 | 2190 |
| ENSG00000141510 | TP53    |  320 |  305 |  315 |  980 | 1020 | 1005 |
| ENSG00000124762 | CDKN1A  |  145 |  160 |  150 |  720 |  745 |  690 |
| ENSG00000087088 | BAX     |  280 |  295 |  270 |  610 |  595 |  640 |
| ENSG00000112715 | VEGFA   |  410 |  425 |  395 |  780 |  760 |  815 |
| ENSG00000171791 | BCL2    |  605 |  590 |  620 |  220 |  240 |  210 |
| ENSG00000148773 | MKI67   | 1850 | 1900 | 1820 |  560 |  580 |  545 |
| ENSG00000136997 | MYC     | 1420 | 1395 | 1450 |  480 |  510 |  495 |
| ENSG00000136244 | IL6     |   95 |  110 |   88 |  130 |  105 |  145 |

---

## 🧾 Gene metadata

A second table — keyed on `gene_id` — that travels alongside the counts. Sessions on dictionaries (02), Pandas merges (08), and the capstone (12) join this in.

| gene_id | symbol | role_category | expected_direction |
|---------|--------|---------------|---------------------|
| ENSG00000075624 | ACTB    | housekeeping     | stable |
| ENSG00000111640 | GAPDH   | housekeeping     | stable |
| ENSG00000166710 | B2M     | housekeeping     | stable |
| ENSG00000167658 | RPL13   | housekeeping     | stable |
| ENSG00000141510 | TP53    | dna_damage       | up |
| ENSG00000124762 | CDKN1A  | cell_cycle_arrest | up |
| ENSG00000087088 | BAX     | apoptosis        | up |
| ENSG00000112715 | VEGFA   | stress_response  | up (mild) |
| ENSG00000171791 | BCL2    | anti_apoptotic   | down |
| ENSG00000148773 | MKI67   | proliferation    | down |
| ENSG00000136997 | MYC     | proliferation    | down |
| ENSG00000136244 | IL6     | cytokine         | variable |

---

## 🧪 Sample metadata

| sample_id | condition | replicate | batch |
|-----------|-----------|-----------|-------|
| ctrl_1  | control | 1 | A |
| ctrl_2  | control | 2 | A |
| ctrl_3  | control | 3 | B |
| treat_1 | treated | 1 | A |
| treat_2 | treated | 2 | B |
| treat_3 | treated | 3 | B |

> 🔑 **Why the `batch` column exists.** Two of the six samples (`ctrl_3`, `treat_2`, `treat_3` versus the rest) were processed in a different sequencing batch. Session 11 uses this to discuss **technical** vs. **biological** variation. Most early sessions can ignore the column.

---

## 🧰 How to load it (three flavours)

Use whichever loader matches the session you are in. All three produce equivalent views of the same numbers.

### A) Pure Python (works from Session 02 onward)

```python
# data/rnaseq_loader_plain.py
gene_ids = [
    "ENSG00000075624", "ENSG00000111640", "ENSG00000166710", "ENSG00000167658",
    "ENSG00000141510", "ENSG00000124762", "ENSG00000087088", "ENSG00000112715",
    "ENSG00000171791", "ENSG00000148773", "ENSG00000136997", "ENSG00000136244",
]
gene_symbols = ["ACTB", "GAPDH", "B2M", "RPL13",
                "TP53", "CDKN1A", "BAX", "VEGFA",
                "BCL2", "MKI67", "MYC", "IL6"]

sample_ids = ["ctrl_1", "ctrl_2", "ctrl_3", "treat_1", "treat_2", "treat_3"]
conditions = ["control", "control", "control", "treated", "treated", "treated"]

counts = [
    [2510, 2480, 2530, 2495, 2515, 2470],  # ACTB
    [1810, 1790, 1825, 1805, 1780, 1820],  # GAPDH
    [1490, 1505, 1480, 1495, 1510, 1485],  # B2M
    [2210, 2195, 2225, 2200, 2215, 2190],  # RPL13
    [ 320,  305,  315,  980, 1020, 1005],  # TP53
    [ 145,  160,  150,  720,  745,  690],  # CDKN1A
    [ 280,  295,  270,  610,  595,  640],  # BAX
    [ 410,  425,  395,  780,  760,  815],  # VEGFA
    [ 605,  590,  620,  220,  240,  210],  # BCL2
    [1850, 1900, 1820,  560,  580,  545],  # MKI67
    [1420, 1395, 1450,  480,  510,  495],  # MYC
    [  95,  110,   88,  130,  105,  145],  # IL6
]
```

*Expected shape:* `counts` is a list of 12 rows, each a list of 6 integers.

### B) NumPy (Session 05 onward)

```python
import numpy as np

counts = np.array([
    [2510, 2480, 2530, 2495, 2515, 2470],
    [1810, 1790, 1825, 1805, 1780, 1820],
    [1490, 1505, 1480, 1495, 1510, 1485],
    [2210, 2195, 2225, 2200, 2215, 2190],
    [ 320,  305,  315,  980, 1020, 1005],
    [ 145,  160,  150,  720,  745,  690],
    [ 280,  295,  270,  610,  595,  640],
    [ 410,  425,  395,  780,  760,  815],
    [ 605,  590,  620,  220,  240,  210],
    [1850, 1900, 1820,  560,  580,  545],
    [1420, 1395, 1450,  480,  510,  495],
    [  95,  110,   88,  130,  105,  145],
], dtype=np.int64)
# counts.shape -> (12, 6)
```

*Expected shape:* `(12, 6)`, dtype `int64`.

### C) Pandas (Session 07 onward)

```python
import pandas as pd
from io import StringIO

csv_data = """gene_id,symbol,ctrl_1,ctrl_2,ctrl_3,treat_1,treat_2,treat_3
ENSG00000075624,ACTB,2510,2480,2530,2495,2515,2470
ENSG00000111640,GAPDH,1810,1790,1825,1805,1780,1820
ENSG00000166710,B2M,1490,1505,1480,1495,1510,1485
ENSG00000167658,RPL13,2210,2195,2225,2200,2215,2190
ENSG00000141510,TP53,320,305,315,980,1020,1005
ENSG00000124762,CDKN1A,145,160,150,720,745,690
ENSG00000087088,BAX,280,295,270,610,595,640
ENSG00000112715,VEGFA,410,425,395,780,760,815
ENSG00000171791,BCL2,605,590,620,220,240,210
ENSG00000148773,MKI67,1850,1900,1820,560,580,545
ENSG00000136997,MYC,1420,1395,1450,480,510,495
ENSG00000136244,IL6,95,110,88,130,105,145
"""
counts_df = pd.read_csv(StringIO(csv_data))
# counts_df.shape -> (12, 8)   # 2 metadata cols + 6 sample cols
```

The two metadata tables (gene and sample) can be loaded the same way; their content is exactly as shown in the [Gene metadata](#-gene-metadata) and [Sample metadata](#-sample-metadata) tables above.

---

## 🧮 Notes on simulation, scale, and integrity

> ⚠️ **This dataset is simulated.** It is not derived from a real experiment. The values were hand-tuned to produce a clean pedagogical signal with realistic-looking variability. Do not use these numbers for any biological claim.

A few design choices worth knowing:

- **Magnitudes** roughly resemble what a small sub-selected gene panel might look like in a real RNA-seq experiment (hundreds to a few thousand reads), but a real experiment has tens of thousands of genes — many at very low counts.
- **Replicate noise** is intentionally small (a few percent) so beginners can *see* the signal. Session 11 introduces stronger noise to discuss when a signal stops being trustworthy.
- **No missing values** in the canonical version. Session 08 (Pandas wrangling) deliberately injects an `NaN` into one cell to exercise missing-data handling.
- **Integer counts only.** Once we normalize in Session 06, values become floats — that's the boundary between raw and processed data.

---

## 🔁 How each session uses it

| Session | What it does with the dataset |
|---------|-------------------------------|
| 01 — Setup & basics | Print one gene's six values; compute a mean by hand. |
| 02 — Data structures | Wrap genes/samples in lists, dicts, tuples, sets. |
| 03 — Functions | Write `fold_change(gene_row)`, `summarize_sample(col)`. |
| 04 — OOP | Build an `Experiment` class that owns the matrix + metadata. |
| 05 — NumPy fundamentals | Load as `ndarray`; per-gene and per-sample stats. |
| 06 — Broadcasting | Library-size normalization (each column ÷ column total). |
| 07 — Pandas foundations | Load as DataFrame; index by gene; merge with metadata. |
| 08 — Pandas wrangling | Group by condition; long-format reshape; impute one NaN. |
| 09 — Matplotlib | Heatmap, per-gene boxplot, volcano-style scatter. |
| 10 — Linear algebra | Sample-sample dot products; intuition for PCA. |
| 11 — Probability & stats | Replicate variance, two-sample test on one gene. |
| 12 — Capstone | Full pipeline run end-to-end on this matrix. |

🔑 **Anchor the numbers in memory.** By the end of the guide you will recognize, for example, that TP53 sits around 300 in control and 1,000 in treated. That recognition is the point — the dataset is small enough to learn *as data*, not just process.

---

[← Home](../README.md) | [Next → Session 01: Python Setup & Basics](../sessions/session-01-python-setup-and-basics.md)
