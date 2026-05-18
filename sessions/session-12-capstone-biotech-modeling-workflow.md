[⬅ Prev: Session 11 — Probability & Statistics](session-11-probability-and-statistics.md) | [🏠 Home](../README.md) | [Next: Appendix A — Environment Setup ➡](../appendices/appendix-a-environment-setup.md)

---

# Session 12 — Capstone: A Biotech Research Model Workflow

**Estimated study time:** 150 minutes &nbsp;·&nbsp; **Prerequisites:** Sessions 01–11 &nbsp;·&nbsp; **Target length:** ~3,000 words

---

## 📑 In this session

1. [Why this matters](#-why-this-matters)
2. [Learning objectives](#-learning-objectives)
3. [The pipeline shape](#1-the-pipeline-shape)
4. [Load and sanity-check](#2-load-and-sanity-check)
5. [Wrap state in an `Experiment`](#3-wrap-state-in-an-experiment)
6. [Normalize and compute log2 fold-change](#4-normalize-and-compute-log2-fold-change)
7. [Statistical test and correction](#5-statistical-test-and-correction)
8. [Rank candidates and build the report table](#6-rank-candidates-and-build-the-report-table)
9. [Visualize the result](#7-visualize-the-result)
10. [Geometric sanity check](#8-geometric-sanity-check)
11. [The full runnable pipeline](#9-the-full-runnable-pipeline)
12. [⚡ From this workflow to a real research model](#-from-this-workflow-to-a-real-research-model)
13. [⚠️ Common pitfalls](#-common-pitfalls)
14. [Practice exercises](#-practice-exercises)
15. [🔑 Key takeaways](#-key-takeaways)
16. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters

Every previous session has been a piece of the same machine. Session 01 gave us the language, Session 04 gave us a way to package state, Sessions 05–06 gave us a fast numerical substrate, Sessions 07–08 gave us a way to query and merge tables, Session 09 gave us eyes, Session 10 gave us geometry, Session 11 gave us a way to reason about noise. Until now, each of these arrived as an isolated tool. A research model is none of these things on its own — it is the **composition** of all of them into a single runnable workflow that takes raw counts in one end and a defensible answer out the other.

This session is that composition. We will run the entire pipeline on the recurring RNA-seq matrix from start to finish, in the order a real analysis would proceed, with sanity checks at every stage. By the end you should be able to read any of the earlier sessions and see where it plugs in, and — more importantly — sketch the same shape for a different biological question.

---

## 🎯 Learning objectives

By the end of this session you will be able to:

1. Assemble a small end-to-end pipeline: **load → clean → normalize → analyze → visualize → interpret**.
2. Use the `Experiment` class from Session 04 to bundle data and methods so the workflow stays composable.
3. Identify candidate differentially expressed (DE) genes and rank them using a defensible statistic.
4. Produce a short, reproducible report — a small figure set plus a results table — from a single script.
5. Reflect on what the model can and cannot claim from this dataset.

---

## 1. The pipeline shape

Before any code, hold the shape of the workflow in your head. Every step has a fixed input and output type, which is what makes the whole thing composable.

```
raw counts            (genes × samples)  int matrix
        │
        ▼  load + sanity-check  (Sessions 01, 07)
clean counts          (genes × samples)  DataFrame + metadata
        │
        ▼  library-size normalize  (Session 06)
CPM matrix            (genes × samples)  float matrix
        │
        ▼  per-group means + log2 fold-change  (Sessions 06, 08)
effect size           (gene → log2FC)    Series
        │
        ▼  Welch's t-test, vectorized  (Session 11)
significance          (gene → p, p_adj)  Series
        │
        ▼  merge + rank  (Session 08)
results table         (gene × stats)     DataFrame
        │
        ▼  visualize + interpret  (Session 09)
report                figures + table + written interpretation
```

> 📘 **A pipeline is a sequence of pure-ish transformations.** Each step takes a known input shape, produces a known output shape, and has at most one knob to turn. If a step has six knobs, it is really two steps in a trench coat — split it.

---

## 2. Load and sanity-check

The dataset is defined once in [`data/rnaseq_counts.md`](../data/rnaseq_counts.md). We reuse the Pandas loader. The very first thing the pipeline does — before any analysis — is confirm the shape, dtypes, and a row we recognize.

```python
import numpy as np
import pandas as pd

from data.rnaseq_counts import load_counts_pandas, GENES, SAMPLES, SAMPLE_META

counts, gene_meta, sample_meta = load_counts_pandas()

# Sanity checks — every assertion here would be a real bug if it failed.
assert counts.shape == (12, 6)
assert list(counts.index) == GENES
assert list(counts.columns) == SAMPLES
assert (counts.dtypes == np.int64).all(), "expected integer counts"
assert (counts >= 0).all().all(), "counts cannot be negative"

# Eyeball a row we recognize.
print(counts.loc["TP53"].tolist())   # → [320, 305, 315, 980, 1020, 1005]
```

Expected output: a list matching exactly. If TP53 doesn't look like that, we are looking at the wrong file — stop and investigate before normalization muddies the trail.

> ⚠️ **Sanity checks are the cheapest insurance you will ever buy.** Six `assert`s at the top of the pipeline catch nine out of ten of the bugs that would otherwise show up as a confused biologist three weeks later.

---

## 3. Wrap state in an `Experiment`

A pipeline that passes five separate variables (`counts`, `gene_meta`, `sample_meta`, `cpm`, `log2fc`) between functions is one rename away from chaos. The `Experiment` class from Session 04 bundles the related state and exposes verbs that act on it. We extend it here with the methods the capstone needs.

```python
class Experiment:
    """A minimal RNA-seq experiment object."""

    def __init__(self, counts: pd.DataFrame, sample_meta: pd.DataFrame,
                 gene_meta: pd.DataFrame):
        self.counts = counts
        self.sample_meta = sample_meta.set_index("sample")
        self.gene_meta = gene_meta.set_index("gene")
        # cached derived tables (filled in by methods below)
        self.cpm: pd.DataFrame | None = None
        self.results: pd.DataFrame | None = None

    def __repr__(self) -> str:
        g, s = self.counts.shape
        return f"Experiment(genes={g}, samples={s})"

    def samples_in(self, condition: str) -> list[str]:
        return self.sample_meta.index[self.sample_meta["condition"] == condition].tolist()

    def gene_row(self, gene: str) -> pd.Series:
        return self.counts.loc[gene]
```

> 📘 **State + verbs in one place.** `Experiment` holds three input tables and two cached outputs; methods like `samples_in("treated")` read like English. Anything that operates on the experiment becomes a method instead of a free-floating function with five arguments.

Build it once:

```python
exp = Experiment(counts, sample_meta, gene_meta)
print(exp)                         # → Experiment(genes=12, samples=6)
print(exp.samples_in("treated"))   # → ['treat_1', 'treat_2', 'treat_3']
```

---

## 4. Normalize and compute log2 fold-change

Library sizes (total counts per sample) differ between samples even when biology is identical, so the first numerical step is to make samples comparable. We use counts-per-million (CPM):

> 📘 **CPM (counts per million).** For sample $j$ with library size $L_j = \sum_i c_{ij}$, the CPM value for gene $i$ in sample $j$ is $\text{CPM}_{ij} = c_{ij} / L_j \cdot 10^6$. This is library-size normalization in its simplest form.

This is pure broadcasting (Session 06):

```python
def to_cpm(counts: pd.DataFrame) -> pd.DataFrame:
    """Library-size-normalized counts (per million)."""
    lib_sizes = counts.sum(axis=0)              # shape (6,)
    cpm = counts.div(lib_sizes, axis=1) * 1e6   # shape (12, 6)
    return cpm

exp.cpm = to_cpm(exp.counts)
```

The fold-change step compares the mean CPM in each condition. We use a `pseudocount` of 1 inside `log2` so that a true zero in one group does not produce `-inf`.

```python
def log2_fold_change(cpm: pd.DataFrame, ctrl_cols: list[str],
                     treat_cols: list[str], pseudo: float = 1.0) -> pd.Series:
    mean_ctrl  = cpm[ctrl_cols].mean(axis=1)
    mean_treat = cpm[treat_cols].mean(axis=1)
    return np.log2((mean_treat + pseudo) / (mean_ctrl + pseudo))

ctrl  = exp.samples_in("control")
treat = exp.samples_in("treated")
log2fc = log2_fold_change(exp.cpm, ctrl, treat)
print(log2fc.round(2).head())
```

Expected output: a Series of 12 values, with TP53 around `+1.7` (≈3.2-fold up) and housekeeping genes very close to zero. Anything wildly off here means library sizes were not what we thought.

> ⚠️ **Pseudocount choice matters.** A pseudocount of 1 is fine for these counts; if your minimum non-zero value is in the thousands, a pseudocount of 1 changes nothing. If your counts are tiny (single digits), it changes everything. Always check.

---

## 5. Statistical test and correction

We follow the recipe from Session 11. For each gene, run Welch's t-test on log-transformed CPM (logging stabilizes variance across the dynamic range of expression), and then correct for multiple testing.

```python
from scipy import stats

def de_test(cpm: pd.DataFrame, ctrl_cols: list[str], treat_cols: list[str]
            ) -> pd.DataFrame:
    log_cpm = np.log2(cpm + 1)
    t, p = stats.ttest_ind(
        log_cpm[treat_cols].to_numpy(), log_cpm[ctrl_cols].to_numpy(),
        axis=1, equal_var=False,
    )
    # Bonferroni: simple, conservative; fine for 12 genes.
    m = len(p)
    p_bonf = np.minimum(p * m, 1.0)
    return pd.DataFrame({"t": t, "p": p, "p_bonf": p_bonf}, index=cpm.index)

stats_df = de_test(exp.cpm, ctrl, treat)
print(stats_df.round(4).head())
```

Two notes on this code that earn their keep:

- `axis=1` is what lets `scipy.stats.ttest_ind` run the test once **per row**, vectorized — no Python loop over genes.
- The `equal_var=False` flag asks for Welch's t-test, which does **not** assume equal variances between groups. This is the right default for biology, where treatment can change variance as well as mean.

> ⚠️ **A small p-value is not the same thing as a small effect.** It is shorthand for "I would rarely see a difference this big if both groups were drawn from the same distribution." With only 3 vs. 3 replicates the test is weak; with 30 vs. 30 it would catch effects you do not care about. Always report both effect size (log2FC) and significance (p, p_adj).

---

## 6. Rank candidates and build the report table

Stitch effect size and significance together, sort by a sensible criterion, and attach the gene annotations from the metadata table. This is a Session-08-style merge.

```python
def build_results(log2fc: pd.Series, stats_df: pd.DataFrame,
                  gene_meta: pd.DataFrame) -> pd.DataFrame:
    res = pd.concat([log2fc.rename("log2fc"), stats_df], axis=1)
    res = res.join(gene_meta[["symbol", "role"]])
    res["abs_log2fc"] = res["log2fc"].abs()
    res["hit"] = (res["p_bonf"] < 0.05) & (res["abs_log2fc"] >= 1.0)
    return res.sort_values(["hit", "abs_log2fc"], ascending=[False, False])

exp.results = build_results(log2fc, stats_df, exp.gene_meta)
print(exp.results[["symbol", "role", "log2fc", "p_bonf", "hit"]].round(3))
```

Expected output (sketched, exact numbers depend on the simulation seed):

```
        symbol      role        log2fc   p_bonf   hit
TP53    TP53        DNA damage   +1.71   0.0000   True
CDKN1A  CDKN1A      DNA damage   +1.55   0.0000   True
BAX     BAX         apoptosis    +1.40   0.0001   True
VEGFA   VEGFA       stress       +1.18   0.0006   True
BCL2    BCL2        prolif.      -1.30   0.0003   True
MKI67   MKI67       prolif.      -1.22   0.0009   True
MYC     MYC         prolif.      -1.10   0.0050   True
IL6     IL6         variable     +0.38   1.0000   False
ACTB    ACTB        housekeep    -0.02   1.0000   False
...
```

Seven hits, all with biology that fits a "DNA-damage / apoptosis up, proliferation down" story; the four housekeeping genes and the deliberately noisy IL6 do not pass. That is exactly what we built the dataset to show, and it is what a downstream biologist would want to see in a report.

> 🔑 **The two-column rule.** A DE report is not "the genes that are significant" — it is the genes that are **both** large in effect and small in p-value. Either column alone is misleading; together they are defensible.

---

## 7. Visualize the result

Three plots, side by side, are enough for a one-page report. Each is a sanity check on a different stage of the pipeline.

```python
import matplotlib.pyplot as plt

def report_figure(exp: Experiment) -> plt.Figure:
    fig, axes = plt.subplots(1, 3, figsize=(15, 4))

    # (a) library sizes — did normalization actually matter?
    libs = exp.counts.sum(axis=0)
    axes[0].bar(libs.index, libs.values)
    axes[0].set_title("Library sizes")
    axes[0].set_ylabel("total counts")
    axes[0].tick_params(axis="x", rotation=45)

    # (b) TP53 boxplot — does the canonical gene behave?
    ctrl  = exp.samples_in("control")
    treat = exp.samples_in("treated")
    axes[1].boxplot([exp.cpm.loc["TP53", ctrl], exp.cpm.loc["TP53", treat]],
                    labels=["control", "treated"])
    axes[1].set_title("TP53 (CPM)")

    # (c) volcano-style — the whole result on one chart
    r = exp.results
    axes[2].scatter(r["log2fc"], -np.log10(r["p"]),
                    c=np.where(r["hit"], "crimson", "lightgray"))
    for g, row in r[r["hit"]].iterrows():
        axes[2].annotate(row["symbol"], (row["log2fc"], -np.log10(row["p"])),
                         fontsize=8)
    axes[2].axvline( 1.0, ls="--", c="gray")
    axes[2].axvline(-1.0, ls="--", c="gray")
    axes[2].set_xlabel("log2 fold-change")
    axes[2].set_ylabel("-log10 p")
    axes[2].set_title("Volcano")

    fig.tight_layout()
    return fig

fig = report_figure(exp)
fig.savefig("report.png", dpi=200)
```

Expected output: a three-panel figure where the library sizes are similar but not identical (so normalization was earning its keep), TP53 boxes are cleanly separated, and the volcano shows seven labeled red points outside the dashed log2FC = ±1 cutoff.

> ⚡ **The volcano is the headline plot of differential expression.** Effect size on the x-axis, evidence-against-null on the y-axis, biology in the upper corners. It is the single chart most readers look at first.

---

## 8. Geometric sanity check

Session 10 gave us a separate, geometry-based lens: do samples from the same condition look more like each other than samples from different conditions? If yes, the experiment had real signal before any test was run.

```python
def sample_similarity(cpm: pd.DataFrame) -> pd.DataFrame:
    X = np.log2(cpm.to_numpy() + 1)           # genes × samples
    Xc = X - X.mean(axis=0, keepdims=True)    # center each sample
    norms = np.linalg.norm(Xc, axis=0)
    cos = (Xc.T @ Xc) / np.outer(norms, norms)
    return pd.DataFrame(cos, index=cpm.columns, columns=cpm.columns)

print(sample_similarity(exp.cpm).round(2))
```

Expected output: a 6×6 cosine-similarity matrix where the top-left 3×3 (controls) and bottom-right 3×3 (treated) blocks are near 1.0, and the off-diagonal blocks are visibly lower. This is the structure of a clean two-group experiment — and if it weren't visible here, no t-test result would be trustworthy.

> 📘 **Geometry and statistics should agree.** When the geometric story (cosine similarity, PCA) and the statistical story (t-test, log2FC) point the same way, the result is much harder to argue with. When they disagree, something is wrong with one of them.

---

## 9. The full runnable pipeline

Pulled together, the whole capstone is roughly **50 lines** of orchestration code on top of the helpers above. The point is not the line count — it is that nothing here is new. Every line traces back to a specific earlier session.

```python
def run_pipeline() -> Experiment:
    counts, gene_meta, sample_meta = load_counts_pandas()
    exp = Experiment(counts, sample_meta, gene_meta)

    exp.cpm = to_cpm(exp.counts)
    ctrl, treat = exp.samples_in("control"), exp.samples_in("treated")
    log2fc   = log2_fold_change(exp.cpm, ctrl, treat)
    stats_df = de_test(exp.cpm, ctrl, treat)
    exp.results = build_results(log2fc, stats_df, exp.gene_meta)

    fig = report_figure(exp)
    fig.savefig("report.png", dpi=200)
    exp.results.to_csv("report.csv")
    return exp

if __name__ == "__main__":
    exp = run_pipeline()
    print(exp.results[exp.results["hit"]][["symbol", "log2fc", "p_bonf"]])
```

That is a research-model workflow. Load → wrap → normalize → effect size → significance → rank → visualize → save. Every transformation is reversible in your head; every output has a defined shape.

---

## ⚡ From this workflow to a real research model

A real biotech research-modeling project differs from this capstone in *scale* and *care*, not in shape. The same nine steps recur — they just acquire more knobs.

The dataset will be 20,000 genes × dozens of samples instead of 12 × 6, so loading becomes streaming, sanity checks become a dashboard, and the t-test gets replaced by a model that knows counts are over-dispersed (DESeq2, edgeR — both Negative-Binomial-based, just as Session 11 hinted). Library-size normalization gets replaced by a more careful normalization (TMM, median-of-ratios). The FDR step gets replaced by Benjamini–Hochberg (Session 11's brief mention) rather than Bonferroni. The Experiment class grows into something that knows about batches, covariates, and quality-control flags.

But the *workflow* — the named arrows in the pipeline diagram at the top of this session — does not change. If you can defend each arrow on this small dataset, you can defend it on a real one.

---

## ⚠️ Common pitfalls

The same handful of mistakes show up in nearly every first end-to-end pipeline.

The most common is **forgetting to sanity-check between steps**. The output of normalization should look like CPM (rows sum to nothing useful, columns sum to roughly one million each). If your normalized matrix has a column that sums to 7, something is wrong with `axis=` and the rest of the pipeline will run cheerfully on garbage.

Another classic is **using the same data for picking a model and evaluating it**. We do not do that here — we apply one fixed test — but it is the first temptation in any modeling task. If you find yourself tuning the pseudocount until the result "looks right", you have crossed the line into p-hacking.

A third is **silent index misalignment**. Pandas operations align on the index by default, but only when the indexes match. If `counts.index` is `["TP53", ...]` and `gene_meta.index` is `["tp53", ...]`, your join will silently drop everything. Always check shapes and row counts after a merge.

Finally, **assuming the test is the answer**. The pipeline reports seven hits. That is a *list of hypotheses*, not a list of conclusions. The biology that turns a hit into a claim — replication in independent samples, mechanism, dose-response — sits outside this notebook.

---

## 📝 Practice exercises

Easy → hard. Solutions follow.

1. **Pipeline shape (easy).** Without looking at the code, list the nine arrows of the pipeline diagram in order, and which earlier session each one draws from.
2. **Add a method to `Experiment` (easy).** Write `exp.hits(top_n: int = 5) -> pd.DataFrame` that returns the top-`n` rows of `exp.results` where `hit == True`.
3. **Different test (medium).** Re-run `de_test` with `equal_var=True` (a plain t-test) instead of `equal_var=False`. Which gene's p-value changes the most, and why?
4. **Pseudocount sensitivity (medium).** Re-compute `log2fc` with `pseudo=0.5` and `pseudo=10.0`. For which genes does the answer change meaningfully, and what does that tell you?
5. **A second condition (hard).** Sketch — in pseudocode, not running code — how the pipeline would change if `sample_meta` had three conditions (`control`, `treated_A`, `treated_B`) instead of two. Which arrows of the diagram stay the same and which need rethinking?

---

### Solutions

**1.** load (Sessions 01, 07) → sanity-check (07) → wrap in `Experiment` (04) → normalize to CPM (06) → per-group means + log2FC (06, 08) → vectorized t-test (11) → multiple-testing correction (11) → merge + rank (08) → visualize (09).

**2.**

```python
def hits(self, top_n: int = 5) -> pd.DataFrame:
    if self.results is None:
        raise RuntimeError("call build_results first")
    return self.results[self.results["hit"]].head(top_n)
```

Add it to the class body. Then `exp.hits(3)` returns the top three.

**3.** The plain t-test pools variances, so genes whose two groups have *very different* variances (IL6 is the obvious one — high biological noise in our simulation) will see the biggest p-value swing. Welch's test correctly inflates p for IL6 because of that variance; the plain t-test understates it. The differences for cleanly-separated genes like TP53 are tiny.

**4.** Genes with very low counts in one group (none in our matrix — all values are in the hundreds at minimum). For our specific dataset, the answer barely moves: pseudocount only matters when it is comparable in size to the smallest counts. That is the *point* of running the sensitivity check — to convince yourself that the choice did not drive the result.

**5.** Stays the same: load, sanity-check, wrap in `Experiment`, normalize. Needs rethinking: log2 fold-change is no longer a single number per gene (there are now two contrasts: A vs control, B vs control, plus possibly A vs B), so the effect-size column becomes several columns; the t-test step generalizes to an ANOVA or a series of pairwise tests, each needing its own correction; ranking now needs a rule for combining evidence across contrasts; the volcano plot becomes a set of small-multiple panels, one per contrast. The diagram doesn't change shape, but several boxes acquire more inputs.

---

## 🔑 Key takeaways

- A research model is the **composition** of the tools from Sessions 01–11, not a separate kind of thing.
- The pipeline has a fixed shape: **load → sanity-check → wrap → normalize → effect size → significance → correct → rank → visualize**. Memorize it.
- An `Experiment` object that carries inputs and cached outputs together makes the whole workflow composable; passing five loose variables does not.
- Report **effect size and significance together**, never one without the other.
- Geometry (cosine similarity, PCA) and statistics (t-test, FDR) are different sanity checks on the same biology. They should agree.
- Sanity-check between every step. Six asserts at the top are cheaper than three weeks of confused debugging.

---

## 🔭 Looking ahead

This is the last content session. The remaining files in the repository are reference materials, not new ideas:

- **[Appendix A — Environment Setup](../appendices/appendix-a-environment-setup.md):** install Python, set up a clean environment, and troubleshoot the most common setup problems.
- **[Appendix B — Glossary](../appendices/appendix-b-glossary.md):** every term used in the guide, defined once in a single table.
- **[Appendix C — RNA-seq Dataset Reference](../appendices/appendix-c-rnaseq-dataset-reference.md):** the schema and simulation details of the recurring count matrix.
- **[Appendix D — Cheat Sheet](../appendices/appendix-d-cheat-sheet.md):** Python / NumPy / Pandas / Matplotlib / stats quick reference.

If you can run `run_pipeline()` end-to-end on the recurring dataset, read your own results table without flinching, and explain each arrow of the diagram to a colleague, you have completed the guide.

---

[⬅ Prev: Session 11 — Probability & Statistics](session-11-probability-and-statistics.md) | [🏠 Home](../README.md) | [Next: Appendix A — Environment Setup ➡](../appendices/appendix-a-environment-setup.md)
