# Build Tracker — Python & Quantitative Foundations for Biotechnology Research Modeling

This file is the single source of truth for the build state of this Study Guide repository. It is updated after every file is drafted or revised. **Read only this file** to know where the build stands — do not re-read completed session files just to check progress.

---

## 📊 File Build Status

Legend: `Pending` = not yet created · `Drafted` = file written, awaiting review · `Approved` = signed off, do not rewrite.

| #  | File | Type | Status |
|----|------|------|--------|
| 00 | `README.md` | Landing page / index | Drafted |
| 00 | `progress.md` | Build tracker (this file) | Drafted |
| 00 | `LICENSE` | License (CC-BY-4.0) | Drafted |
| 00 | `CITATION.cff` | Citation metadata | Drafted |
| 00 | `assets/README.md` | Asset folder placeholder | Drafted |
| 00 | `data/rnaseq_counts.md` | Recurring dataset reference | Drafted |
| 01 | `sessions/session-01-python-setup-and-basics.md` | Session | Drafted |
| 02 | `sessions/session-02-core-data-structures.md` | Session | Drafted |
| 03 | `sessions/session-03-functions-and-modular-code.md` | Session | Drafted |
| 04 | `sessions/session-04-classes-and-oop.md` | Session | Drafted |
| 05 | `sessions/session-05-numpy-fundamentals.md` | Session | Drafted |
| 06 | `sessions/session-06-numpy-broadcasting-and-vectorization.md` | Session | Drafted |
| 07 | `sessions/session-07-pandas-foundations.md` | Session | Drafted |
| 08 | `sessions/session-08-pandas-data-wrangling.md` | Session | Drafted |
| 09 | `sessions/session-09-matplotlib-visualization.md` | Session | Drafted |
| 10 | `sessions/session-10-linear-algebra-intuition.md` | Session | Drafted |
| 11 | `sessions/session-11-probability-and-statistics.md` | Session | Drafted |
| 12 | `sessions/session-12-capstone-biotech-modeling-workflow.md` | Session (capstone) | Drafted |
| A  | `appendices/appendix-a-environment-setup.md` | Appendix | Drafted |
| B  | `appendices/appendix-b-glossary.md` | Appendix | Drafted |
| C  | `appendices/appendix-c-rnaseq-dataset-reference.md` | Appendix | Drafted |
| D  | `appendices/appendix-d-cheat-sheet.md` | Appendix | Drafted |

**Total planned files:** 22 (1 README, 1 tracker, 1 LICENSE, 1 CITATION.cff, 1 assets/README, 1 dataset, 12 sessions, 4 appendices)

---

## 🗺️ Session Map

The guide is organized as **12 sequential sessions** taking a learner from zero Python / zero quantitative background to an applied level that can confidently support biotech research modeling. The recurring example throughout is a small simulated **RNA-seq count matrix** (genes × samples, with `control` vs. `treated` replicates), introduced once in `data/rnaseq_counts.md`.

### Rationale for 12 sessions

The syllabus lists 11 topic areas, but two areas benefit from being split for pedagogical clarity:

- **NumPy** is split into (a) array fundamentals and (b) broadcasting / vectorization, because broadcasting is the conceptual bridge to all downstream matrix math and deserves its own focused session.
- **Pandas** is kept as two sessions (foundations + wrangling) as already implied by the syllabus.
- The **Integration / Capstone** is its own session that ties the whole guide back to a research-model workflow.

All other topics map 1:1 to a session.

---

### Session 01 — Python Setup & Basics
- **Filename:** `sessions/session-01-python-setup-and-basics.md`
- **Prerequisites:** none (entry point)
- **Estimated study time:** 90 min
- **Target word count:** 2,500
- **Learning objectives:**
  1. Install Python and run a script or notebook in a clean environment.
  2. Use variables, the core scalar types (`int`, `float`, `str`, `bool`), and arithmetic / comparison / logical operators.
  3. Control flow with `if` / `elif` / `else`, `for`, `while`, and `break` / `continue`.
  4. Read and reason about Python error messages.
  5. Run a tiny script that reports basic stats on one gene's expression values.
- **Biotech tie-in:** Establishes the environment in which every later piece of the research model will run; first taste of computing on real-looking expression numbers.

### Session 02 — Core Data Structures
- **Filename:** `sessions/session-02-core-data-structures.md`
- **Prerequisites:** Session 01
- **Estimated study time:** 90 min
- **Target word count:** 2,700
- **Learning objectives:**
  1. Choose between `list`, `tuple`, `dict`, and `set` based on access pattern and mutability.
  2. Index, slice, iterate, comprehend (list/dict comprehensions).
  3. Nest structures to represent gene annotations and per-sample readings.
  4. Use common methods (`append`, `update`, `keys`, `items`, set operations).
  5. Reason about time/space cost qualitatively (lookup vs. ordered iteration).
- **Biotech tie-in:** Models gene metadata (IDs, symbols, pathways) and per-sample readings before reaching for heavier tools.

### Session 03 — Functions & Modular Code
- **Filename:** `sessions/session-03-functions-and-modular-code.md`
- **Prerequisites:** Sessions 01–02
- **Estimated study time:** 90 min
- **Target word count:** 2,700
- **Learning objectives:**
  1. Define functions with positional, keyword, default, and `*args`/`**kwargs` arguments.
  2. Understand return values, multiple returns, and local vs. global scope.
  3. Write small, testable, single-purpose functions.
  4. Organize code into modules and import them.
  5. Add docstrings and basic type hints.
- **Biotech tie-in:** Encapsulates reusable steps (normalize counts, compute fold-change) so the analysis pipeline can be assembled and re-run.

### Session 04 — Classes & Object-Oriented Programming
- **Filename:** `sessions/session-04-classes-and-oop.md`
- **Prerequisites:** Session 03
- **Estimated study time:** 100 min
- **Target word count:** 2,800
- **Learning objectives:**
  1. Define classes with `__init__`, attributes, and methods.
  2. Understand instances vs. classes; `self`; dunder methods (`__repr__`, `__len__`).
  3. Use composition and (lightly) inheritance.
  4. Decide *when* OOP helps vs. when plain functions are enough.
  5. Wrap the RNA-seq dataset in an `Experiment` class with helper methods.
- **Biotech tie-in:** Provides the object skeleton a research model will hang on — `Experiment`, `Sample`, `Gene` — making downstream pipelines composable.

### Session 05 — NumPy Fundamentals
- **Filename:** `sessions/session-05-numpy-fundamentals.md`
- **Prerequisites:** Sessions 01–03
- **Estimated study time:** 100 min
- **Target word count:** 2,800
- **Learning objectives:**
  1. Create NumPy `ndarray`s; understand `shape`, `dtype`, `ndim`.
  2. Index and slice 1D / 2D arrays; use boolean and fancy indexing.
  3. Apply array-wise reductions (`mean`, `sum`, `std`) along axes.
  4. Convert between Python lists and arrays; understand memory differences vs. lists.
  5. Compute per-gene and per-sample summary statistics on the count matrix.
- **Biotech tie-in:** The count matrix is naturally a 2D array; NumPy is the substrate for every quantitative operation in the model.

### Session 06 — NumPy Broadcasting & Vectorization
- **Filename:** `sessions/session-06-numpy-broadcasting-and-vectorization.md`
- **Prerequisites:** Session 05
- **Estimated study time:** 90 min
- **Target word count:** 2,600
- **Learning objectives:**
  1. State the broadcasting rules and predict whether two shapes are compatible.
  2. Replace explicit Python loops with vectorized expressions.
  3. Normalize a count matrix per-sample (e.g., divide each column by its total).
  4. Use `np.where`, masking, and conditional updates safely.
  5. Recognize when broadcasting silently does the wrong thing (axis mismatches).
- **Biotech tie-in:** Library-size normalization and per-gene scaling — both core preprocessing steps — are pure broadcasting operations.

### Session 07 — Pandas Foundations
- **Filename:** `sessions/session-07-pandas-foundations.md`
- **Prerequisites:** Sessions 05–06
- **Estimated study time:** 100 min
- **Target word count:** 2,800
- **Learning objectives:**
  1. Create and inspect `Series` and `DataFrame` objects.
  2. Read and write CSV/TSV; preserve dtypes and index correctly.
  3. Select rows/columns with `loc`, `iloc`, and boolean masks.
  4. Add, rename, drop columns; reset and set indices.
  5. Build a tidy DataFrame view of the count matrix plus sample metadata.
- **Biotech tie-in:** Pandas is how the count matrix and the sample-metadata table get joined and queried in real workflows.

### Session 08 — Pandas Data Wrangling
- **Filename:** `sessions/session-08-pandas-data-wrangling.md`
- **Prerequisites:** Session 07
- **Estimated study time:** 100 min
- **Target word count:** 2,900
- **Learning objectives:**
  1. Filter, sort, and rank rows by expression/conditions.
  2. Group and aggregate with `groupby` (e.g., mean expression per condition).
  3. Merge/join expression data with gene annotations or sample metadata.
  4. Handle missing data (`NaN`) — detect, fill, drop, impute simply.
  5. Reshape with `melt` / `pivot` between wide and long formats.
- **Biotech tie-in:** The "control vs. treated" comparison is a `groupby` + merge problem at heart; this is the data-prep engine for the model.

### Session 09 — Matplotlib & Visualization for Biological Data
- **Filename:** `sessions/session-09-matplotlib-visualization.md`
- **Prerequisites:** Sessions 05–08
- **Estimated study time:** 90 min
- **Target word count:** 2,700
- **Learning objectives:**
  1. Understand the Figure / Axes model; create line, bar, scatter, hist, and heatmap plots.
  2. Customize titles, axes, ticks, legends, and color scales.
  3. Plot distributions and per-gene expression across samples.
  4. Build a basic volcano-plot-style scatter from fold-change and significance values.
  5. Save publication-readable figures (resolution, layout, sensible defaults).
- **Biotech tie-in:** Visual sanity checks are the first line of defense against a broken pipeline; volcano-style scatter is a staple of differential-expression reporting.

### Session 10 — Linear Algebra Intuition for Biology
- **Filename:** `sessions/session-10-linear-algebra-intuition.md`
- **Prerequisites:** Sessions 05–06
- **Estimated study time:** 100 min
- **Target word count:** 2,800
- **Learning objectives:**
  1. Interpret vectors and matrices as data, not abstract symbols.
  2. Compute dot products and understand them as similarity / projection.
  3. Multiply matrices; reason about shape compatibility and meaning.
  4. Read the count matrix geometrically (genes-as-vectors-in-sample-space).
  5. Build intuition for dimensionality reduction (PCA in concept, not derivation).
- **Biotech tie-in:** Gene-similarity, sample-similarity, and PCA-style summaries all rest on these primitives; the model thinks in matrix-shaped objects.

### Session 11 — Probability & Statistics Foundations
- **Filename:** `sessions/session-11-probability-and-statistics.md`
- **Prerequisites:** Sessions 05–06, helpful: 08
- **Estimated study time:** 110 min
- **Target word count:** 3,000
- **Learning objectives:**
  1. Compute and interpret mean, variance, standard deviation, and quantiles.
  2. Recognize key distributions used with count data (Normal, Poisson, Negative Binomial — at concept level).
  3. Reason about conditional probability and an intuition for Bayes' rule.
  4. Quantify replicate variation and the difference between technical and biological noise.
  5. Run a simple two-sample comparison (e.g., t-test concept + practical calculation) on one gene.
- **Biotech tie-in:** Differential-expression and significance calls live and die on these ideas; the model's output is only as trustworthy as its handling of variation.

### Session 12 — Capstone: A Biotech Research Model Workflow
- **Filename:** `sessions/session-12-capstone-biotech-modeling-workflow.md`
- **Prerequisites:** Sessions 01–11
- **Estimated study time:** 150 min
- **Target word count:** 3,000
- **Learning objectives:**
  1. Assemble a small end-to-end pipeline: load → clean → normalize → analyze → visualize → interpret.
  2. Use the `Experiment` class to wrap state and methods together.
  3. Identify candidate differentially expressed genes and rank them.
  4. Produce a short, reproducible report (figures + table + written interpretation).
  5. Reflect on validity: what the model can and cannot claim from this data.
- **Biotech tie-in:** This *is* the research-model workflow in miniature — everything earlier in the guide collapses into one runnable analysis.

---

## 📎 Appendix Plan

| ID | File | Purpose |
|----|------|---------|
| A | `appendices/appendix-a-environment-setup.md` | Install Python, set up a virtual environment, install packages, run notebooks/scripts, troubleshoot common setup issues. |
| B | `appendices/appendix-b-glossary.md` | Every term defined on first use in the guide, collected in a single sortable GFM table. |
| C | `appendices/appendix-c-rnaseq-dataset-reference.md` | Full schema of the simulated RNA-seq dataset — shape, columns, biological meaning, how the simulation was constructed, how to (re)load it. |
| D | `appendices/appendix-d-cheat-sheet.md` | One-page-style quick reference: Python syntax, NumPy ops, Pandas ops, plot recipes, stats formulas — all in tables. |

---

## 🧪 Recurring Dataset (Continuity Spine)

A small, simulated RNA-seq **count matrix** (rows = genes, columns = samples) with two conditions — `control` and `treated` — and biological replicates per condition. Realistic enough to be motivating, small enough to fit in a single Markdown file as a reproducible code snippet.

The dataset is defined **once** in `data/rnaseq_counts.md` and then reused in every session:

- Session 02 (data structures): represent gene metadata + per-sample readings.
- Session 05–06 (NumPy): the matrix as an `ndarray`; broadcasting for normalization.
- Session 07–08 (Pandas): tidy DataFrame of counts + metadata; group / merge / filter.
- Session 09 (Matplotlib): per-gene distributions, heatmap, volcano-style scatter.
- Session 10 (Linear algebra): genes-as-vectors and sample-similarity geometry.
- Session 11 (Probability): replicate variance, distribution fit, simple test.
- Session 12 (Capstone): the full pipeline run end-to-end on this same matrix.

---

## 🔁 Build Workflow Reminder

1. One file per turn. Never multiple.
2. Recommended build order: `data/rnaseq_counts.md` → Session 01 → … → Session 12 → Appendix A → B → C → D → `README.md` last.
3. After each file: add nav links inside the file, update this tracker, give a ≤6-line recap, pause for approval.
4. Use the planned filenames above for all cross-links — never rename mid-build.

---

*Awaiting approval of this Session Map before any content files are created.*
