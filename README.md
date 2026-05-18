# Python & Quantitative Foundations for Biotechnology Research Modeling

<p align="center">
  <img src="assets/logo.jpg" alt="@AMB Study Guide logo" width="180" />
</p>

<p align="center">
  <strong>A Study Guide by Biju K Mathew</strong><br/>
  <em>Edition 1.0 · May 2026 · Licensed under <a href="LICENSE">CC-BY-4.0</a></em>
</p>

---

A beginner-to-advanced Study Guide that takes a learner from zero Python and zero quantitative background to the level needed to build a small but real differential-expression pipeline. The whole guide is anchored around one recurring example — a simulated RNA-seq count matrix — so every session deepens the same thread instead of starting over.

If you can read English and have a working terminal, you can complete this guide.

---

## 📑 Contents

1. [Who this guide is for](#-who-this-guide-is-for)
2. [What you will be able to do at the end](#-what-you-will-be-able-to-do-at-the-end)
3. [The recurring example](#-the-recurring-example)
4. [Prerequisites](#-prerequisites)
5. [How the guide is organized](#-how-the-guide-is-organized)
6. [Sessions — full index](#-sessions--full-index)
7. [Appendices](#-appendices)
8. [The dataset file](#-the-dataset-file)
9. [How to use this repo](#-how-to-use-this-repo)
10. [Conventions](#-conventions)
11. [Build status](#-build-status)

---

## 🎯 Who this guide is for

You are at the intended starting line if **any** of the following are true:

- You have a biology or biotech background and want a working command of Python and the quantitative core that real modeling pipelines rest on.
- You have written some Python before but never used NumPy, Pandas, or basic statistics for actual analysis.
- You can manipulate spreadsheets confidently and want to move that intuition into code.
- You have read about RNA-seq or differential expression but never assembled the pipeline yourself.

You are **not** the target audience if you are already comfortable building production bioinformatics pipelines in Python — this guide will be too slow. Skim Sessions 06, 08, and 11 to fill any gaps and stop there.

---

## ⚡ What you will be able to do at the end

By the end of the guide you will be able to:

- Read, write, and modularize Python code: variables, functions, classes, modules.
- Manipulate numerical arrays with NumPy: shape, indexing, broadcasting, vectorized math.
- Wrangle tabular biological data with Pandas: select, group, merge, reshape, handle missing values.
- Produce publication-readable plots with Matplotlib using the Figure/Axes object model.
- Reason about vectors, matrices, dot products, and dimensionality-reduction intuition (PCA via SVD).
- Apply foundational statistics: distributions for count data, t-tests, multiple-testing correction.
- Assemble all of the above into an **end-to-end differential-expression workflow** — load → normalize → test → correct → rank → visualize → interpret.
- Explain what your model *can* and *cannot* claim from its data.

The capstone in Session 12 is a complete runnable pipeline in roughly 120 lines of orchestration code.

---

## 🧪 The recurring example

Every session uses the **same** simulated RNA-seq dataset:

| Item | Value |
|------|-------|
| Genes | 12 (housekeeping, DNA-damage response, apoptosis, proliferation, inflammatory) |
| Samples | 6 (3 control + 3 treated) |
| Storage | A 12 × 6 integer count matrix plus gene and sample metadata tables |
| Source | Defined once in [`data/rnaseq_counts.md`](data/rnaseq_counts.md); fully documented in [Appendix C](appendices/appendix-c-rnaseq-dataset-reference.md) |

The dataset is engineered so that a correctly-built pipeline produces exactly **seven differentially expressed hits** with biology that fits a coherent "DNA-damage / apoptosis up, proliferation down" story. That target result is your regression test — every session refers back to it.

---

## 📦 Prerequisites

Zero formal prerequisites for content. For *running* the code, you will need a working Python install — see [Appendix A — Environment Setup](appendices/appendix-a-environment-setup.md).

In a single line: **Python 3.10+, a terminal, the five packages `numpy pandas scipy matplotlib jupyter`**. That is it.

---

## 🗺️ How the guide is organized

The syllabus is 11 topic areas; the build expands them into **12 sequential sessions** (NumPy is split into fundamentals and broadcasting) plus a **capstone**. Each session has a fixed structure:

1. Navigation line (prev | home | next)
2. H1 title + metadata (time, prerequisites, target word count)
3. In-file Table of Contents
4. ⚡ Why this matters
5. 🎯 Learning objectives
6. 📘 Concepts — plain language first, precise definitions in blockquotes
7. Worked examples on the recurring dataset
8. ⚡ Biotech application callout
9. ⚠️ Common pitfalls
10. Practice exercises (easy → hard) + solutions
11. 🔑 Key takeaways
12. Looking ahead

Sessions are **strictly progressive** — each one builds on what came before. Skipping forward is discouraged unless you already know the prior material.

---

## 📚 Sessions — full index

| # | Session | Time | Prereqs | What you build |
|---|---------|------|---------|----------------|
| 01 | [Python Setup & Basics](sessions/session-01-python-setup-and-basics.md) | 90 min | none | Variables, scalars, control flow, error reading |
| 02 | [Core Data Structures](sessions/session-02-core-data-structures.md) | 90 min | 01 | `list` / `tuple` / `dict` / `set`, comprehensions, cost intuition |
| 03 | [Functions & Modular Code](sessions/session-03-functions-and-modular-code.md) | 90 min | 01–02 | Five argument styles, scope, docstrings, modules |
| 04 | [Classes & Object-Oriented Programming](sessions/session-04-classes-and-oop.md) | 100 min | 03 | The `Experiment` class — state and methods together |
| 05 | [NumPy Fundamentals](sessions/session-05-numpy-fundamentals.md) | 100 min | 01–03 | `ndarray`, shape, indexing (basic / boolean / fancy), axis reductions |
| 06 | [NumPy Broadcasting & Vectorization](sessions/session-06-numpy-broadcasting-and-vectorization.md) | 90 min | 05 | Broadcasting rules; library-size normalization; log2 fold-change |
| 07 | [Pandas Foundations](sessions/session-07-pandas-foundations.md) | 100 min | 05–06 | `Series`, `DataFrame`, `loc` / `iloc`, tidy layout |
| 08 | [Pandas Data Wrangling](sessions/session-08-pandas-data-wrangling.md) | 100 min | 07 | `groupby`, `merge` with `validate=`, `melt` / `pivot`, missing data |
| 09 | [Matplotlib & Visualization for Biological Data](sessions/session-09-matplotlib-visualization.md) | 90 min | 05–08 | Figure / Axes model; boxplot, heatmap, volcano-style scatter |
| 10 | [Linear Algebra Intuition for Biology](sessions/session-10-linear-algebra-intuition.md) | 100 min | 05–06 | Vectors, dot product, cosine similarity, PCA-via-SVD intuition |
| 11 | [Probability & Statistics Foundations](sessions/session-11-probability-and-statistics.md) | 110 min | 05–06 (08 helpful) | Distributions for counts, Welch's t-test, Bonferroni / FDR |
| 12 | [Capstone — A Biotech Research Model Workflow](sessions/session-12-capstone-biotech-modeling-workflow.md) | 150 min | 01–11 | The full end-to-end pipeline in one runnable script |

**Total estimated time:** ≈ 22 hours, comfortably across 4–6 weeks at a few sessions per week.

---

## 📎 Appendices

| ID | Appendix | Use it for |
|----|----------|------------|
| A | [Environment Setup](appendices/appendix-a-environment-setup.md) | Installing Python, virtual environments, packages, troubleshooting |
| B | [Glossary](appendices/appendix-b-glossary.md) | Every term in the guide, defined once, alphabetical, with links to the introducing session |
| C | [RNA-seq Dataset Reference](appendices/appendix-c-rnaseq-dataset-reference.md) | Full schema, simulation design, loaders, expected outcomes |
| D | [Cheat Sheet](appendices/appendix-d-cheat-sheet.md) | Quick-reference tables for Python, NumPy, Pandas, Matplotlib, stats |

---

## 🧬 The dataset file

The canonical dataset code — values, loaders, schema — lives in [`data/rnaseq_counts.md`](data/rnaseq_counts.md). Three byte-identical loaders are provided:

- `COUNTS`, `GENES`, `SAMPLES`, `SAMPLE_META`, `GENE_META` — pure Python literals
- `load_counts_numpy()` → `(X, genes, samples)` — NumPy arrays
- `load_counts_pandas()` → `(counts, gene_meta, sample_meta)` — Pandas DataFrames

Pick whichever matches the tool of the session you are in.

---

## 🛠️ How to use this repo

### Linear path (recommended for first-timers)

1. Read [Appendix A](appendices/appendix-a-environment-setup.md) and get a working environment.
2. Skim the [dataset reference](appendices/appendix-c-rnaseq-dataset-reference.md) so you know what you'll be working with.
3. Work through **Sessions 01 → 12 in order**. For each session: read it, run every code block, do the exercises, check against the solutions.
4. Treat the [glossary](appendices/appendix-b-glossary.md) and the [cheat sheet](appendices/appendix-d-cheat-sheet.md) as reference — open them in a side tab while you read.
5. Finish with the capstone in Session 12. If you can run `run_pipeline()` end-to-end and explain each step to a colleague, you are done.

### Reference path (already know some Python)

- Use the [cheat sheet](appendices/appendix-d-cheat-sheet.md) as the index.
- Skim Sessions 01–04, focus on Sessions 05–11, build the capstone.

### Teaching path

The dataset is small enough to be projected on a screen. Each session is roughly one 90-minute teaching block. The exercise sections are designed for hands-on time at the end of each session.

---

## 🎨 Conventions

The guide uses a small, consistent set of emoji labels so you can scan a session and find what you want:

| Label | Meaning |
|-------|---------|
| 📘 | Concept or formal definition |
| 🎯 | Learning objective |
| ⚡ | Real-world / biotech application |
| ⚠️ | Pitfall to avoid |
| 🔑 | Key takeaway |
| 🔭 | Looking ahead |

All math and code is in fenced blocks (no LaTeX rendering relied on). All comparisons and structured reference content is in GFM pipe tables. All definitions live in blockquotes. The format renders identically on GitHub and on most static-site generators.

---

## 📊 Build status

The repository is built file-by-file under a strict one-file-per-turn workflow. The single source of truth for build state is [`progress.md`](progress.md) — read that file (and only that file) to see what is `Pending`, `Drafted`, or `Approved`.

Current state at time of writing: **all 19 planned files drafted**. Sessions 01–12, appendices A–D, the dataset file, the tracker, and this README.

---

## 🙏 A closing note

The shape of a real research-model workflow is the same shape you will build in Session 12: **load → sanity-check → wrap → normalize → effect size → significance → correct → rank → visualize → interpret**. Everything in the eleven sessions before the capstone is a tool to make one of those arrows reliable.

If at the end you can defend each arrow on this small dataset, you can defend it on a real one. That is what the guide is for.

---

→ Start with **[Session 01 — Python Setup & Basics](sessions/session-01-python-setup-and-basics.md)**.

---

## 📜 License & attribution

© 2026 **Biju K Mathew**. The content of this Study Guide is released under the
[Creative Commons Attribution 4.0 International License (CC-BY-4.0)](LICENSE) —
you are free to share and adapt the material, including for commercial use, provided
you give appropriate credit and indicate if changes were made.

To cite this guide in academic work, see [`CITATION.cff`](CITATION.cff) — GitHub
renders a "Cite this repository" button from that file.

<sub>Authored by Biju K Mathew with AI assistance. Edition 1.0 · May 2026.</sub>
