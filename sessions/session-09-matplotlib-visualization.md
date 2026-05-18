[← Previous: Session 08](session-08-pandas-data-wrangling.md) | [Home](../README.md) | [Next → Session 10: Linear Algebra Intuition](session-10-linear-algebra-intuition.md)

# Session 09 — Matplotlib & Visualization for Biological Data

> ⏱ **Estimated time:** ~90 min · **Prerequisites:** Sessions 05–08 · **Target word count:** ~2,700

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [The Figure / Axes model](#-the-figure--axes-model)
4. [The plots you will use most](#-the-plots-you-will-use-most)
5. [Customizing — titles, ticks, legends, colormaps](#-customizing--titles-ticks-legends-colormaps)
6. [Saving figures](#-saving-figures)
7. [Worked example — three plots for the experiment](#-worked-example--three-plots-for-the-experiment)
8. [Biotech application](#-biotech-application)
9. [Common pitfalls](#-common-pitfalls)
10. [Practice exercises](#-practice-exercises)
11. [Solutions](#-solutions)
12. [Key takeaways](#-key-takeaways)
13. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

A pipeline that produces only numbers is hard to trust. A pipeline that produces a few well-chosen plots is auditable: a contaminated sample shows up immediately on the heatmap, a misplaced normalization step distorts the per-sample distributions, a forgotten log transform makes the fold-change scatter unreadable. Visualization is not decoration — it is **the first line of defense against a broken pipeline.**

Matplotlib is the foundational plotting library that every other Python plotting tool (Seaborn, plotly's static export, even Pandas' `.plot()`) sits on top of. Three plot types — distributions, heatmap, scatter — cover most of what a differential-expression report needs to show. This session builds that vocabulary on the same RNA-seq matrix we have been carrying.

---

## 🎯 Learning objectives

1. Distinguish a Figure (the canvas) from an Axes (one plot area), and use the object-oriented interface.
2. Produce bar, line, scatter, histogram, boxplot, and heatmap-style plots.
3. Customize titles, axis labels, ticks, legends, and colormaps.
4. Save publication-readable figures at sensible resolution and bounding-box.
5. Build a volcano-style scatter from the per-gene fold-change vector.

---

## 🎨 The Figure / Axes model

Matplotlib has two interfaces; you should learn the second one.

- **Pyplot interface.** `plt.plot(x, y); plt.title(...)`. Convenient for one-liners; relies on hidden global state. Easy to misuse in larger code.
- **Object-oriented (OO) interface.** `fig, ax = plt.subplots(); ax.plot(x, y); ax.set_title(...)`. Explicit about which plot you are modifying; works without surprise for multi-panel figures. **Use this.**

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(6, 4))   # one Figure, one Axes
ax.plot([1, 2, 3], [1, 4, 9])
ax.set_title("y = x^2")
plt.show()
```

> 📘 **Figure / Axes.** A `Figure` is the whole canvas (one window or one saved file). An `Axes` is one plot region inside it — what most people call "a plot". One Figure can hold many Axes.

Multi-panel layouts come from `subplots`:

```python
fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(10, 4))
axes[0].plot([1, 2, 3])
axes[1].bar(["a","b"], [10, 20])
```

`axes` here is a NumPy array of Axes — a 1-D array for a row or column, a 2-D array for a grid.

---

## 📊 The plots you will use most

For each, the same three-line pattern: `fig, ax = subplots`; one method call to draw; one or two for labels.

### Bar — categorical values

```python
samples = ["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"]
lib_size = [13145, 13150, 13088, 12495, 12790, 12490]

fig, ax = plt.subplots(figsize=(6, 3))
ax.bar(samples, lib_size)
ax.set_ylabel("total reads")
ax.set_title("Per-sample library size")
```

### Line — ordered values

```python
ax.plot(x, y, marker="o", linestyle="-")
```

Lines are for **ordered** axes (time, dose, position). Do not use lines between unordered categories — it implies a sequence that does not exist.

### Scatter — pairs of measurements

```python
ax.scatter(x, y, s=20, c="steelblue", alpha=0.7)
```

`s=` is marker size, `c=` is colour (single value or per-point array), `alpha=` controls transparency. Scatters are the workhorse of two-variable plots: fold-change vs. significance, gene A vs. gene B, sample-sample.

### Histogram — one distribution

```python
ax.hist(values, bins=20, color="steelblue")
```

Pick `bins` to suit the data; too few hides structure, too many adds noise. A good first pass is `bins=int(sqrt(n))`.

### Boxplot — distributions side by side

```python
ax.boxplot([gene_row_1, gene_row_2, gene_row_3], labels=["TP53","BCL2","ACTB"])
```

Boxplots show median, quartiles, and outliers per group — excellent for comparing per-gene or per-condition distributions.

### Heatmap — matrices

`imshow` is the no-dependency way:

```python
im = ax.imshow(counts, aspect="auto", cmap="viridis")
fig.colorbar(im, ax=ax, label="reads")
```

> ⚠️ **`aspect="auto"` matters.** Default `aspect="equal"` makes pixels square — fine for true images, awful for a 12×6 expression matrix where 12 ≫ 6.

---

## 🛠 Customizing — titles, ticks, legends, colormaps

A handful of methods cover 90% of customization.

```python
ax.set_title("TP53 expression by condition")
ax.set_xlabel("sample"); ax.set_ylabel("read count")
ax.set_xlim(0, 6); ax.set_ylim(0, None)         # None = auto
ax.set_xticks(range(6))
ax.set_xticklabels(samples, rotation=45, ha="right")
ax.legend(loc="upper right")
ax.grid(alpha=0.3)
```

For multiple series on one Axes, supply `label=` to each plot call and call `ax.legend()` once.

### Colormaps

A **colormap** maps a numeric value to a colour. Choice matters more than people think.

| Family | Use for | Examples |
|--------|---------|----------|
| Sequential | one-way scales (low → high) | `viridis`, `cividis`, `magma` |
| Diverging | values around a centre (down ↔ up) | `RdBu_r`, `coolwarm`, `PiYG` |
| Categorical | unordered groups | `tab10`, `Set1` |

> ⚠️ **Avoid `jet` and `rainbow`.** Perceptually non-uniform — equal numerical steps produce unequal colour-distance steps. Default to `viridis` (sequential) or `RdBu_r` (diverging) and you will not be wrong.

For diverging maps to make sense, centre the colour scale at zero: `vmin=-vmax`. Otherwise the colour zero point drifts and "no change" stops being neutral.

---

## 💾 Saving figures

```python
fig.savefig("volcano.png", dpi=300, bbox_inches="tight")
fig.savefig("volcano.pdf", bbox_inches="tight")
```

| Argument | Effect |
|----------|--------|
| `dpi=300` | publication-quality raster (use 150 for screens) |
| `bbox_inches="tight"` | crops blank margins |
| `transparent=True` | transparent background (good for slides) |
| `format="pdf"` | vector output (infinite zoom, smaller files for line plots) |

Save *before* `plt.show()` in scripts — some backends close the figure after display.

---

## 🧪 Worked example — three plots for the experiment

The three plots that any RNA-seq report needs.

```python
import numpy as np
import matplotlib.pyplot as plt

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
samples  = ["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"]
is_treat = np.array([False, False, False, True, True, True])

# --- Plot 1: per-gene boxplot, one box per gene ---
fig1, ax1 = plt.subplots(figsize=(8, 4))
ax1.boxplot([counts[i] for i in range(12)], labels=symbols, vert=True)
ax1.set_ylabel("read count")
ax1.set_title("Per-gene expression distribution (all 6 samples)")
ax1.tick_params(axis="x", rotation=45)

# --- Plot 2: heatmap of the matrix (rows = genes, cols = samples) ---
fig2, ax2 = plt.subplots(figsize=(6, 5))
im = ax2.imshow(counts, aspect="auto", cmap="viridis")
ax2.set_xticks(range(6)); ax2.set_xticklabels(samples, rotation=45, ha="right")
ax2.set_yticks(range(12)); ax2.set_yticklabels(symbols)
ax2.set_title("Expression heatmap (raw counts)")
fig2.colorbar(im, ax=ax2, label="reads")

# --- Plot 3: volcano-style scatter ---
ctrl_mean  = counts[:, ~is_treat].mean(axis=1)
treat_mean = counts[:,  is_treat].mean(axis=1)
log2_fc    = np.log2((treat_mean + 1) / (ctrl_mean + 1))   # x-axis
abs_change = np.abs(treat_mean - ctrl_mean)                # y-axis stand-in for significance

fig3, ax3 = plt.subplots(figsize=(6, 5))
ax3.scatter(log2_fc, abs_change, s=40, c=log2_fc, cmap="RdBu_r",
            vmin=-2.5, vmax=2.5, edgecolor="black")
ax3.axvline(0, color="grey", lw=0.5)
for x, y, sym in zip(log2_fc, abs_change, symbols):
    if abs(x) >= 1:
        ax3.annotate(sym, (x, y), xytext=(4, 4), textcoords="offset points",
                     fontsize=9)
ax3.set_xlabel("log2 fold-change (treated / control)")
ax3.set_ylabel("|treat − ctrl| (proxy for effect size)")
ax3.set_title("Candidate differentially-expressed genes")

# Save them
fig1.savefig("fig1_boxplot.png", dpi=200, bbox_inches="tight")
fig2.savefig("fig2_heatmap.png", dpi=200, bbox_inches="tight")
fig3.savefig("fig3_volcano.png", dpi=200, bbox_inches="tight")
```

What each plot tells you at a glance:

- **Boxplot** — housekeeping genes (ACTB, GAPDH, RPL13) sit at high stable values; TP53 and CDKN1A boxes are wide because control and treated values are far apart; IL6 sits low.
- **Heatmap** — three clearly redder rows (BAX, CDKN1A, TP53, VEGFA) on the right (treated columns), three darker rows on the right (BCL2, MKI67, MYC). Visual confirmation of the DE pattern.
- **Volcano-style scatter** — TP53, CDKN1A, BAX, VEGFA stand out to the right; BCL2, MYC, MKI67 to the left. Housekeeping genes cluster around `x = 0`.

(The genuine volcano plot replaces the y-axis with `-log10(p)` from a real statistical test, which we lay the groundwork for in Session 11.)

---

## ⚡ Biotech application

The three-plot bundle above is the **minimum sanity check** any DE analysis should ship with. The boxplot reveals an outlier sample (a box positioned away from its peers). The heatmap reveals contamination or batch effects (whole-column colour shifts). The volcano scatter reveals whether the analysis found anything. If any of the three looks wrong, stop and find out why before believing the candidate list.

---

## ⚠️ Common pitfalls

> ⚠️ **Mixing pyplot and OO APIs.** Pick one. Once you have an `ax`, do everything via `ax.<method>` until the figure is done.

> ⚠️ **`imshow` with default aspect.** A 20,000 × 6 matrix becomes a vertical hair without `aspect="auto"`.

> ⚠️ **Rainbow / `jet` colormaps.** Perceptually non-uniform and inaccessible for colour-blind viewers. Use `viridis` (sequential) or `RdBu_r` (diverging).

> ⚠️ **Diverging map without `vmin=-vmax`.** The colour zero drifts off the data's actual zero, making "no change" look like a change.

> ⚠️ **No colorbar on a heatmap.** The colours are uninterpretable. `fig.colorbar(im, ax=ax)` is one line.

> ⚠️ **`plt.show()` before `savefig`.** Some backends close the figure on show; save first.

---

## ✍ Practice exercises

Use the same `counts`, `symbols`, and `samples` as in the worked example. Solutions follow.

1. **(easy)** Build a bar chart of per-sample library sizes (`counts.sum(axis=0)`). Rotate the x-axis labels 45°.
2. **(easy)** Plot a histogram of all 72 raw count values flattened. Use 20 bins.
3. **(medium)** Build a 1×2 figure: left panel a boxplot of TP53's counts split by condition (two boxes: control, treated); right panel the same for BCL2. Share the y-axis.
4. **(medium-hard)** Heatmap of the **log2-transformed** matrix `np.log2(counts + 1)`, using `viridis`, with gene symbols on the y-axis and sample IDs on the x-axis. Add a colourbar labelled `"log2(count + 1)"`.
5. **(harder)** Volcano-style scatter of `log2_fc` vs `abs(log2_fc)` (effect-size proxy). Colour the points by `log2_fc` with a diverging colormap centred at 0 (`vmin=-vmax`). Annotate any gene with `|log2_fc| >= 1`. Save the figure as `volcano.png` at 200 dpi.

---

### 🔓 Solutions

```python
import numpy as np
import matplotlib.pyplot as plt
# (counts, symbols, samples, is_treat as in the worked example)

# 1.
fig, ax = plt.subplots(figsize=(6, 3))
ax.bar(samples, counts.sum(axis=0))
ax.set_ylabel("library size")
ax.tick_params(axis="x", rotation=45)

# 2.
fig, ax = plt.subplots()
ax.hist(counts.flatten(), bins=20, color="steelblue")
ax.set_xlabel("read count"); ax.set_ylabel("frequency")

# 3.
i_tp53 = list(symbols).index("TP53")
i_bcl2 = list(symbols).index("BCL2")
fig, axes = plt.subplots(1, 2, figsize=(8, 4), sharey=True)
for ax, idx, sym in zip(axes, [i_tp53, i_bcl2], ["TP53","BCL2"]):
    ax.boxplot([counts[idx, ~is_treat], counts[idx, is_treat]],
               labels=["control","treated"])
    ax.set_title(sym)
axes[0].set_ylabel("read count")

# 4.
log_counts = np.log2(counts + 1)
fig, ax = plt.subplots(figsize=(6, 5))
im = ax.imshow(log_counts, aspect="auto", cmap="viridis")
ax.set_xticks(range(6)); ax.set_xticklabels(samples, rotation=45, ha="right")
ax.set_yticks(range(12)); ax.set_yticklabels(symbols)
fig.colorbar(im, ax=ax, label="log2(count + 1)")

# 5.
ctrl  = counts[:, ~is_treat].mean(axis=1)
treat = counts[:,  is_treat].mean(axis=1)
log2_fc    = np.log2((treat + 1) / (ctrl + 1))
abs_change = np.abs(log2_fc)
vmax = max(abs(log2_fc.min()), abs(log2_fc.max()))

fig, ax = plt.subplots(figsize=(6, 5))
ax.scatter(log2_fc, abs_change, c=log2_fc, cmap="RdBu_r",
           vmin=-vmax, vmax=vmax, s=50, edgecolor="black")
for x, y, s in zip(log2_fc, abs_change, symbols):
    if abs(x) >= 1:
        ax.annotate(s, (x, y), xytext=(4, 4), textcoords="offset points")
ax.axvline(0, color="grey", lw=0.5)
ax.set_xlabel("log2 fold-change"); ax.set_ylabel("|log2 fold-change|")
fig.savefig("volcano.png", dpi=200, bbox_inches="tight")
```

`fig, axes = plt.subplots(1, 2, sharey=True)` keeps the two panels on the same y-scale — essential for honest visual comparison.

---

## 🔑 Key takeaways

- Figure = canvas, Axes = one plot. Use the OO interface (`fig, ax = plt.subplots()`).
- Six plot types cover almost every figure a DE report needs: bar, line, scatter, hist, boxplot, heatmap (`imshow`).
- Use `viridis` for sequential data and `RdBu_r` (with `vmin=-vmax`) for diverging fold-change.
- Always add a colourbar to a heatmap; always label axes; never use rainbow.
- Three plots — distributions, heatmap, volcano-style scatter — are the minimum sanity check for any DE analysis.
- `fig.savefig(...)` with `dpi=200+` and `bbox_inches="tight"` is the publication-friendly default.

---

## ➡️ Looking ahead

Session 10 leaves direct plotting behind and steps into **linear algebra intuition** — treating the count matrix as a geometric object so concepts like sample similarity and dimensionality reduction stop feeling like magic.

---

[← Previous: Session 08](session-08-pandas-data-wrangling.md) | [Home](../README.md) | [Next → Session 10: Linear Algebra Intuition](session-10-linear-algebra-intuition.md)
