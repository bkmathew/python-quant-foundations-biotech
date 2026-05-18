[⬅ Prev: Appendix B — Glossary](appendix-b-glossary.md) | [🏠 Home](../README.md) | [Next: Appendix D — Cheat Sheet ➡](appendix-d-cheat-sheet.md)

---

# Appendix C — RNA-seq Dataset Reference

The full schema, biological rationale, simulation design, and loading recipes for the dataset that runs as the continuity spine through every session of the guide. If you want to use the dataset outside the guide — for your own practice, a teaching exercise, or a sanity-test of a new tool — this appendix is the standalone reference.

The canonical *code* lives in [`data/rnaseq_counts.md`](../data/rnaseq_counts.md). This appendix is the *documentation* of that file: what each number means and why it was chosen.

---

## 📑 Contents

1. [What the dataset is](#1-what-the-dataset-is)
2. [Schema at a glance](#2-schema-at-a-glance)
3. [The full count matrix](#3-the-full-count-matrix)
4. [Gene catalog](#4-gene-catalog)
5. [Sample catalog](#5-sample-catalog)
6. [Design rationale](#6-design-rationale)
7. [How the counts were chosen](#7-how-the-counts-were-chosen)
8. [Loading the data](#8-loading-the-data)
9. [Expected analytical outcomes](#9-expected-analytical-outcomes)
10. [Limitations and honest caveats](#10-limitations-and-honest-caveats)

---

## 1. What the dataset is

A **simulated bulk RNA-seq count matrix** representing a tiny two-condition experiment: a small panel of 12 genes measured in 6 samples (3 control, 3 treated). The numbers in each cell are integer read counts, the kind of value an RNA-seq pipeline emits after alignment and counting.

The dataset is deliberately small, deliberately clean (signal is visually obvious), and deliberately mixed in interpretation (one noisy gene, four housekeeping genes, several treatment-responsive genes). It is built to be the *right size for learning*: large enough that vectorized code matters, small enough that you can print the whole matrix without scrolling.

> 📘 **The dataset is not real data.** It is constructed to *behave like* real RNA-seq for teaching purposes. The biological story (treatment activates the DNA-damage / apoptosis program, suppresses proliferation) is a plausible composite drawn from real responses, but the numbers themselves are designed, not measured.

---

## 2. Schema at a glance

| Component | Type | Shape | Notes |
|-----------|------|-------|-------|
| `counts` | integer matrix | 12 × 6 | Rows = genes, columns = samples |
| `sample_meta` | table | 6 × 3 | `sample`, `condition`, `batch` |
| `gene_meta` | table | 12 × 3 | `gene_id`, `symbol`, `role` |

All three tables share keys: `counts.index` matches `gene_meta["gene_id"]`, and `counts.columns` matches `sample_meta["sample"]`.

> ⚠️ **Order matters.** The row/column order of `counts` is the canonical order for the guide. If you re-shuffle rows or columns and then forget you did, every later cross-reference (gene symbols, batch labels) will silently misalign. Pandas `loc`-based access (`counts.loc["TP53"]`) is order-independent and the recommended pattern.

---

## 3. The full count matrix

The 12 × 6 integer matrix, exactly as used in every session of the guide:

| gene_id | ctrl_1 | ctrl_2 | ctrl_3 | treat_1 | treat_2 | treat_3 |
|---------|-------:|-------:|-------:|--------:|--------:|--------:|
| ACTB    |   5120 |   4980 |   5050 |    5090 |    5005 |    5145 |
| GAPDH   |   4015 |   3980 |   4055 |    4070 |    4010 |    3995 |
| B2M     |   2010 |   1985 |   2030 |    2025 |    2000 |    1995 |
| RPL13   |   3020 |   3055 |   2985 |    3010 |    3045 |    2995 |
| TP53    |    320 |    305 |    315 |     980 |    1020 |    1005 |
| CDKN1A  |    150 |    145 |    160 |     440 |     460 |     430 |
| BAX     |    250 |    245 |    260 |     660 |     645 |     680 |
| VEGFA   |    410 |    395 |    420 |     905 |     890 |     920 |
| BCL2    |    805 |    815 |    790 |     325 |     315 |     335 |
| MKI67   |   1205 |   1190 |   1220 |     510 |     495 |     525 |
| MYC     |    605 |    615 |    595 |     280 |     290 |     275 |
| IL6     |    180 |     95 |    145 |     220 |     110 |     175 |
| **Total** | **18090** | **17805** | **18025** | **18515** | **18285** | **18475** |

Library sizes vary by about 4% — small enough that not normalizing would *almost* work, large enough that normalization clearly earns its place. Several sessions exploit this gap.

---

## 4. Gene catalog

Each row is a real human gene; the symbols and roles match the published biology. The "role" column is the simulation's design label and is what you should group on for sanity checks.

| gene_id | symbol | role | Brief biological note |
|---------|--------|------|------------------------|
| ACTB    | ACTB    | Housekeeping | β-actin; cytoskeletal, expressed at high stable levels in nearly all cell types. |
| GAPDH   | GAPDH   | Housekeeping | Glycolysis enzyme; classic loading-control gene. |
| B2M     | B2M     | Housekeeping | β-2 microglobulin; stable cell-surface component. |
| RPL13   | RPL13   | Housekeeping | Ribosomal protein L13; expression scales with general protein synthesis. |
| TP53    | TP53    | DNA-damage response | The "guardian of the genome"; transcription factor activated on stress / damage. |
| CDKN1A  | CDKN1A  | DNA-damage response | Encodes p21, a direct downstream target of TP53; halts the cell cycle. |
| BAX     | BAX     | Apoptosis | Pro-apoptotic Bcl-2 family member; activated downstream of TP53. |
| VEGFA   | VEGFA   | Stress / hypoxia | Vascular endothelial growth factor A; up-regulated under hypoxia and many stresses. |
| BCL2    | BCL2    | Proliferation / anti-apoptosis | Pro-survival; its down-regulation is part of the apoptosis program. |
| MKI67   | MKI67   | Proliferation | Cell-cycle marker; expression drops when cells exit the cycle. |
| MYC     | MYC     | Proliferation | Master proliferation transcription factor; down-regulated when growth halts. |
| IL6     | IL6     | Inflammatory (variable) | Cytokine; biologically real but with naturally high donor-to-donor variability. |

> 📘 **Three groups, one noisy outlier.** Four housekeeping genes (negative controls), three "up in treated" genes (DNA damage / apoptosis), three "down in treated" genes (proliferation), one stress gene (modest up), and one deliberately noisy gene (IL6) — the gene panel is engineered to make every session's analytical lesson visible at a glance.

---

## 5. Sample catalog

| sample  | condition | batch | Notes |
|---------|-----------|:-----:|-------|
| ctrl_1  | control   |   A   | Reference replicate, batch A. |
| ctrl_2  | control   |   A   | Reference replicate, batch A. |
| ctrl_3  | control   |   B   | Reference replicate, batch B — same biology, different prep day. |
| treat_1 | treated   |   A   | Treated replicate, batch A. |
| treat_2 | treated   |   B   | Treated replicate, batch B. |
| treat_3 | treated   |   B   | Treated replicate, batch B. |

The `batch` column is the lever Session 11 uses to talk about technical vs biological variation: samples processed on the same day cluster slightly more tightly than across-batch comparisons, even within the same condition. The batch structure is deliberately *not* fully confounded with condition (each batch has at least one control and one treated sample) so that batch effects are separable from biological effects in principle.

---

## 6. Design rationale

The dataset is built around four pedagogical constraints. Knowing them helps you read its numbers correctly.

**Small enough to print.** The whole matrix has to fit in a single Markdown table and be eyeballed by a reader. That caps it at roughly 12 × 6.

**Big enough that vectorization matters.** A 2 × 2 toy matrix wouldn't motivate broadcasting or `groupby`. With 12 × 6, looping is annoying enough that vectorized expressions feel like a win.

**Mixed signal-to-noise per gene.** A reader should encounter genes where the signal is obvious (TP53), genes where it's clear but smaller (VEGFA), genes where there is no signal at all (the four housekeeping genes), and a gene where the signal is *swamped* by noise (IL6). All four classes are needed to teach the difference between effect size and significance.

**Realistic-feeling library sizes.** Total counts of ~18,000 per sample, with small per-sample variation, mirror the *ratios* (not absolute numbers) seen in real RNA-seq after subsetting to a few genes. Library-size normalization gives slightly different but visually similar results — exactly the regime where the teaching point lands.

> ⚡ **Why not just download a real dataset?** Real datasets force the learner to spend three weeks on file formats and aligners before they ever see a vectorized expression. This dataset gets you to the conceptual core — load, normalize, compare, visualize — on day one.

---

## 7. How the counts were chosen

The numbers in §3 were *constructed*, not sampled. Each gene was assigned a control baseline, a treatment fold-change, and a small amount of replicate-to-replicate jitter:

| Gene group | Baseline (per sample) | Fold-change (treated / control) | Replicate jitter |
|------------|-----------------------|---------------------------------|------------------|
| Housekeeping (ACTB, GAPDH, B2M, RPL13) | 2,000–5,000 | ~1.0 (no change) | ±1–2 % |
| DNA-damage (TP53, CDKN1A, BAX)         |   150–320  | ~2.7×–3.2× (up)  | ±3–5 % |
| Stress (VEGFA)                          |     ~400   | ~2.2× (up)        | ±2 % |
| Proliferation (BCL2, MKI67, MYC)        |   600–1,200 | ~0.4×–0.5× (down) | ±3 % |
| Inflammatory / noisy (IL6)              |   ~140 (variable) | ~1.1× (no clean signal) | ±40 % |

The jitter is small enough that a 3-vs-3 t-test reliably detects the designed changes (≈7 genes pass `p_bonf < 0.05 & |log2FC| ≥ 1`) and reliably *fails* to detect the four housekeeping genes and IL6. This is the desired outcome — it makes the result table legible without making the statistical question trivial.

> 📘 **The dataset is under-dispersed compared to reality.** Real RNA-seq counts follow a Negative Binomial with non-trivial dispersion (Session 11). Real biological replicates vary by 10–30%, not 1–5%. The teaching dataset compresses that noise so the *shape* of the analysis is visible — at the cost of looking suspiciously well-behaved. A real dataset would need more sophisticated tools (DESeq2 / edgeR) for the same conclusions.

---

## 8. Loading the data

Three loaders live in [`data/rnaseq_counts.md`](../data/rnaseq_counts.md). All three return the same numbers in the same order.

### Pure Python

```python
from data.rnaseq_counts import COUNTS, GENES, SAMPLES, SAMPLE_META, GENE_META

# COUNTS is a list of lists, GENES and SAMPLES are lists of strings.
print(GENES[4], COUNTS[4])
# → TP53 [320, 305, 315, 980, 1020, 1005]
```

### NumPy

```python
from data.rnaseq_counts import load_counts_numpy

X, genes, samples = load_counts_numpy()
print(X.shape, X.dtype)             # → (12, 6) int64
print(X[genes.tolist().index("TP53")])  # → [320 305 315 980 1020 1005]
```

### Pandas (the canonical loader for Sessions 07+)

```python
from data.rnaseq_counts import load_counts_pandas

counts, gene_meta, sample_meta = load_counts_pandas()
print(counts.shape)                 # → (12, 6)
print(counts.loc["TP53"].tolist())  # → [320, 305, 315, 980, 1020, 1005]
```

All three are byte-identical in the numbers they return — pick the form that matches the tool you're using in a given session.

---

## 9. Expected analytical outcomes

When you run the Session 12 pipeline on this exact dataset, the result table should look (after sorting) like this. Use it as a sanity-check target for any new pipeline you build.

| gene    | log2FC | p (Welch) | p_bonf | Hit (|log2FC| ≥ 1, p_bonf < 0.05)? |
|---------|-------:|----------:|-------:|:----------------------------------:|
| TP53    | +1.71  | very small | very small | ✅ |
| CDKN1A  | +1.55  | very small | very small | ✅ |
| BAX     | +1.40  |     small  |     small  | ✅ |
| BCL2    | −1.30  |     small  |     small  | ✅ |
| MKI67   | −1.22  |     small  |     small  | ✅ |
| VEGFA   | +1.18  |     small  |     small  | ✅ |
| MYC     | −1.10  |    small   |    small   | ✅ |
| IL6     |  ≈ +0.4 |   moderate | 1.0       | ❌ |
| ACTB    |  ≈ 0   | ≈ 1       | 1.0       | ❌ |
| GAPDH   |  ≈ 0   | ≈ 1       | 1.0       | ❌ |
| B2M     |  ≈ 0   | ≈ 1       | 1.0       | ❌ |
| RPL13   |  ≈ 0   | ≈ 1       | 1.0       | ❌ |

Seven hits, five non-hits, and the biology of the seven hits tells a single coherent story (DNA-damage / apoptosis up, proliferation down). If your pipeline produces a wildly different shape, something earlier in the pipeline is wrong — most likely a normalization or an axis bug. If your pipeline produces this shape but with different exact numbers (because of seed or floating-point differences), you are fine.

> 🔑 **Use this table as a regression test.** Any change to the pipeline should preserve this result. If a new "improvement" makes IL6 a hit or knocks TP53 out of the top, the improvement is wrong.

---

## 10. Limitations and honest caveats

This dataset is a teaching tool. Knowing where it stops being realistic is part of using it well.

The counts are **under-dispersed**. Real biological replicates show much more variance than these 1–5% jitters; this dataset would look implausibly tidy to a working bioinformatician. The reason it works for the guide is that *the shape of the analysis* — what to compute, in what order, with what sanity checks — is the same whether the data are clean or noisy.

There are **only 12 genes**. Real RNA-seq covers ~20,000 genes, and many of the issues that drive real analysis (multiple-testing severity, sparsity, choosing thresholds) are downstream of the much-larger gene count. The Bonferroni correction here corrects for 12 tests, not 20,000.

There are **only 3 replicates per group**. This is on the low end of realistic, and a 3-vs-3 Welch's t-test has wide confidence intervals on its variance estimate. Real studies are increasingly powered to 5–10 replicates per group; this dataset is closer to a pilot experiment in that respect.

The **batch effect is mild**. The `batch` column is included to give Session 11 something to talk about, but the effect built into the numbers is small. In real life, batch can be the dominant source of variance and is the most common cause of irreproducible results.

There is **no normalization beyond library size**. Real RNA-seq workflows use TMM (edgeR), median-of-ratios (DESeq2), or related methods that handle compositional bias. The CPM normalization used here is fine for teaching but is not state-of-the-art.

None of these limitations affect the *teaching value* of the dataset. They affect what you should and should not claim when you graduate to real data — which is the explicit point Session 12 ends on.

---

## 🔑 Key takeaways

- The dataset is **12 genes × 6 samples**, 3 control vs 3 treated, with three accompanying metadata tables.
- Three gene roles are encoded: housekeeping (negative controls), treatment-responsive (DE up or down), and inflammatory/noisy (a deliberate non-hit).
- Library sizes vary by ~4% — enough that normalization matters, small enough that it isn't a dominant signal.
- Three byte-identical loaders (pure Python, NumPy, Pandas) live in `data/rnaseq_counts.md`.
- A correctly-implemented Session 12 pipeline yields **7 hits** with biology that fits a coherent DNA-damage / apoptosis story.
- The dataset is intentionally cleaner than reality. Use its results to validate your *pipeline shape*, not as evidence of how real analyses look.

---

[⬅ Prev: Appendix B — Glossary](appendix-b-glossary.md) | [🏠 Home](../README.md) | [Next: Appendix D — Cheat Sheet ➡](appendix-d-cheat-sheet.md)
