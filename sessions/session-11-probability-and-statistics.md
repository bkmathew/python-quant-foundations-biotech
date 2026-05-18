[← Previous: Session 10](session-10-linear-algebra-intuition.md) | [Home](../README.md) | [Next → Session 12: Capstone — Biotech Modeling Workflow](session-12-capstone-biotech-modeling-workflow.md)

# Session 11 — Probability & Statistics Foundations

> ⏱ **Estimated time:** ~110 min · **Prerequisites:** Sessions 05–06, helpful: 08 · **Target word count:** ~3,000

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Descriptive statistics — mean, variance, std, quantiles](#-descriptive-statistics--mean-variance-std-quantiles)
4. [Distributions you will meet with count data](#-distributions-you-will-meet-with-count-data)
5. [Sampling, estimators, and why variance dominates](#-sampling-estimators-and-why-variance-dominates)
6. [Conditional probability and Bayes — intuition only](#-conditional-probability-and-bayes--intuition-only)
7. [Technical vs. biological variation](#-technical-vs-biological-variation)
8. [Two-sample comparison — the t-test](#-two-sample-comparison--the-t-test)
9. [Multiple testing](#-multiple-testing)
10. [Worked example — from variation to a defensible call](#-worked-example--from-variation-to-a-defensible-call)
11. [Biotech application](#-biotech-application)
12. [Common pitfalls](#-common-pitfalls)
13. [Practice exercises](#-practice-exercises)
14. [Solutions](#-solutions)
15. [Key takeaways](#-key-takeaways)
16. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Up to now we have been comfortable saying *"TP53's treated mean is 3.2× its control mean."* That sentence is incomplete. Every measurement is one realization out of many possible ones that the same experimental setup could have produced; the three control replicates could just as easily have come out a bit higher, a bit lower, a bit more spread. Statistics is the discipline that turns *"the numbers say X"* into *"the numbers support X with this much confidence, given this much noise."*

This session covers the smallest set of probability and statistics you need to make defensible calls on the RNA-seq matrix — descriptive measures of spread, the distributions appropriate to count data, what a comparison test does and what its result means, and the multiple-testing correction that becomes essential when you stop asking about one gene and start asking about thousands.

---

## 🎯 Learning objectives

1. Compute and interpret mean, variance, standard deviation, and quantiles, and explain the `ddof` convention.
2. Identify which distribution (Normal, Poisson, Negative Binomial) is appropriate for which kind of biological measurement.
3. State conditional probability in plain language and give an intuition for Bayes' rule.
4. Decompose replicate variation into technical and biological sources.
5. Run a Welch's t-test on one gene and interpret the t-statistic and p-value.
6. Apply a multiple-testing correction (Bonferroni and the idea behind FDR).

---

## 📐 Descriptive statistics — mean, variance, std, quantiles

The four numbers that summarize any 1-D batch of values.

```python
import numpy as np

tp53 = np.array([320, 305, 315, 980, 1020, 1005])

tp53.mean()                  # 657.5 — central tendency
tp53.var(ddof=1)             # ~131,795 — squared spread, sample-corrected
tp53.std(ddof=1)             # ~363 — average distance from mean
np.median(tp53)              # 660.0 — 50th percentile
np.quantile(tp53, 0.25)      # 25th percentile
```

> 📘 **Variance / Standard deviation.** Variance is the average of squared deviations from the mean: `sum((x - mean)**2) / N`. Standard deviation is its square root, restoring the original units. Bigger numbers = wider spread.

The `ddof` (degrees-of-freedom adjustment) deserves a paragraph. The textbook definition divides by `N`; the **sample** estimator divides by `N - 1` (Bessel's correction) so that the result is unbiased for a sample drawn from a larger population. NumPy defaults to `ddof=0` (population); Pandas defaults to `ddof=1` (sample). For tiny replicate sets — three per condition — the difference is large. Use `ddof=1` for RNA-seq replicates unless you have a specific reason not to.

Quantiles are robust to outliers in a way the mean is not. The **median**, the **25th**, and the **75th** percentiles together give you the centre and the spread of a distribution without making any assumption about its shape — exactly what a boxplot draws.

| Measure | Symbol | Resistant to outliers? | Same units as data? |
|---------|--------|------------------------|---------------------|
| mean    | μ̂      | no  | yes |
| median  |        | yes | yes |
| variance | σ²    | no  | no  (units²) |
| std    | σ      | no  | yes |
| IQR    | —      | yes | yes |

---

## 🎲 Distributions you will meet with count data

A **distribution** is a shape — a description of how often each value occurs. Three distributions account for almost all situations in biotech modelling.

### Normal (Gaussian)

```
shape:   symmetric bell curve, parameters μ (mean) and σ (std)
support: any real number, -∞ to +∞
```

The default model for "many small independent contributions adding up". Log-transformed expression values are often roughly Normal. The Central Limit Theorem makes sample *means* of many distributions tend toward Normal, which is what makes the t-test work.

### Poisson

```
shape:   integer counts in a fixed interval, parameter λ (mean)
support: 0, 1, 2, ...
property: mean = variance = λ
```

The natural model for "rare events in a fixed window": photon arrivals, mutations per kilobase, reads from a single transcript when sequencing is unbiased. Defined by *one* parameter, λ — the mean and variance are forced to be equal.

### Negative Binomial

```
shape:   integer counts with EXTRA variance beyond Poisson
parameters: μ (mean) and a dispersion parameter
property: variance = μ + α * μ²   (α ≥ 0; α = 0 reduces to Poisson)
```

The workhorse for RNA-seq counts. Real biological replicates show variance that *exceeds* their mean, especially at high expression — a phenomenon called **overdispersion**. The Negative Binomial gives a knob (α) to capture that extra spread; DESeq2, edgeR, and other DE tools are at heart "fit a Negative Binomial per gene, then ask whether the means differ between groups."

```python
counts = np.array([
    [2510,2480,2530,2495,2515,2470], [1810,1790,1825,1805,1780,1820],
    [1490,1505,1480,1495,1510,1485], [2210,2195,2225,2200,2215,2190],
    [ 320, 305, 315, 980,1020,1005], [ 145, 160, 150, 720, 745, 690],
    [ 280, 295, 270, 610, 595, 640], [ 410, 425, 395, 780, 760, 815],
    [ 605, 590, 620, 220, 240, 210], [1850,1900,1820, 560, 580, 545],
    [1420,1395,1450, 480, 510, 495], [  95, 110,  88, 130, 105, 145],
])
# illustrate variance > mean for highly expressed genes
treat = counts[:, 3:]
print(np.round(treat.var(axis=1, ddof=1) / treat.mean(axis=1), 2))
# in real data this dispersion ratio is often well above 1
```

The dataset in this guide is *deliberately under-dispersed* (replicates are very tight) so the DE signal is visually obvious. Real data is noisier and the Negative Binomial earns its keep.

---

## 🎯 Sampling, estimators, and why variance dominates

Every measured value is a sample from an underlying distribution. The sample mean `x̄` is an **estimator** of the true (population) mean μ. With *n* replicates, the standard error of the mean — the typical distance between `x̄` and μ — is:

```
SE(x̄) = σ / sqrt(n)
```

The implications for biotech:

- **Doubling replicates does not halve uncertainty.** SE drops by `1/sqrt(2)` ≈ `1/1.41`. To halve uncertainty, quadruple the replicates.
- **Three replicates is the absolute floor.** Two cannot estimate variance; three is the smallest set that gives any estimate of σ at all (with `ddof=1`). Real RNA-seq experiments commonly use 3–6 biological replicates per condition.
- **Variance, not absolute change, determines significance.** A 1.5× fold-change with tight replicates can be more trustworthy than a 5× fold-change with replicate counts spanning an order of magnitude.

> 🔑 **Mental model.** "Mean tells you where the signal is. Variance tells you whether to believe it."

---

## 🔄 Conditional probability and Bayes — intuition only

Conditional probability is "the probability of A *given that* B happened":

```
P(A | B) = P(A and B) / P(B)
```

Bayes' rule re-arranges that into a useful tool:

```
P(H | D) = P(D | H) * P(H) / P(D)
```

In words: *the probability of a hypothesis given the data* equals *the probability of the data given that hypothesis*, times *how plausible the hypothesis was a priori*, divided by *how plausible the data was overall*.

For a research model the practical reading is: a p-value gives you `P(data | null hypothesis)`, but the question you usually *want* answered is `P(hypothesis | data)`. These are not the same — they differ by `P(H) / P(D)`. Pretending they are equal is the most common over-claim in interpretation. Strong evidence (small p) only translates to a confident answer when the hypothesis was a priori plausible.

You will not derive Bayesian models in this guide. The intuition — *p-values are not posteriors* — is enough to read DE results responsibly.

---

## 🧬 Technical vs. biological variation

Replicate variance has multiple sources. The two big ones:

- **Technical variation.** Library prep, sequencing depth, batch effects, machine drift. In principle reducible by better protocols.
- **Biological variation.** Genuine cell-to-cell or animal-to-animal differences. *This is what the experiment is trying to measure against.* You cannot reduce it; you can only average more replicates.

The dataset's `batch` column (in `data/rnaseq_counts.md`) marks `ctrl_1`, `ctrl_2`, `treat_1` as batch A and the rest as batch B. A quick diagnostic: split replicates by batch and check whether the within-batch variance is similar to the across-batch variance. If across-batch is much larger, you have a batch effect to correct.

```python
import numpy as np
# TP53 row, with batch labels
tp53     = np.array([320, 305, 315, 980, 1020, 1005])
batch_A  = tp53[[0, 1, 3]]      # ctrl_1, ctrl_2, treat_1
batch_B  = tp53[[2, 4, 5]]      # ctrl_3, treat_2, treat_3
print(batch_A.var(ddof=1), batch_B.var(ddof=1))
```

For our small clean dataset batch variance is negligible. For a real experiment, a noticeable batch effect requires you either to model it explicitly (include batch as a covariate in your DE test) or to design the experiment so batches do not align with conditions.

---

## ⚖️ Two-sample comparison — the t-test

The simplest "are these two groups' means different?" test. We will use **Welch's** version, which does not assume equal variances — almost always the right choice for biological data.

```
t = (x̄₁ − x̄₂) / sqrt( s₁²/n₁ + s₂²/n₂ )
```

The t-statistic is *signed standardized difference in means*. Compare it to the appropriate t-distribution to get a **p-value** — the probability of seeing a t this extreme (or more) under the null hypothesis that the two means are equal.

```python
from scipy import stats

tp53_ctrl  = np.array([320, 305, 315])
tp53_treat = np.array([980, 1020, 1005])

t, p = stats.ttest_ind(tp53_treat, tp53_ctrl, equal_var=False)
print(t, p)
# t ≈ 96.4, p ≈ 6.7e-7 — overwhelmingly unlikely under H0
```

> 📘 **p-value.** The probability of obtaining a test statistic at least as extreme as the observed one, *assuming the null hypothesis is true*. Small p means the observed data would be surprising if the null were true — not, on its own, that the null is false.

For our dataset every "interesting" gene gets a tiny p-value because replicates are deliberately clean. For real data, expect to see p-values spread across many orders of magnitude.

The t-test assumes (i) independent samples, (ii) approximately Normal data within each group, (iii) finite variance. For RNA-seq counts it is a rough first pass; tools that fit a Negative Binomial directly (DESeq2, edgeR) give better-calibrated p-values, especially for low-count genes.

---

## 🧮 Multiple testing

If you run one test at α = 0.05 you accept a 5% false-positive rate. Run 10,000 independent tests and you expect roughly 500 false positives — a flood that drowns the real signal.

Two corrections:

**Bonferroni.** Use a stricter threshold: `α' = α / m` where *m* is the number of tests. Conservative — very low false-positive rate but kills statistical power. Right when even one false positive is unacceptable.

**False Discovery Rate (FDR, Benjamini–Hochberg).** Control the *proportion* of false positives *among rejections* at q. Less conservative; the standard in genomics where you accept some false positives in exchange for not throwing real biology away.

```python
# Bonferroni: significant at corrected alpha
alpha = 0.05
m     = 12                      # number of genes tested
threshold = alpha / m           # 0.00417
```

`statsmodels.stats.multitest.multipletests` implements BH and other methods. The conceptual point is the bigger one: **a list of p-values across 20,000 genes must be corrected before any interpretation.**

---

## 🧪 Worked example — from variation to a defensible call

End-to-end on the dataset. For each of the 12 genes: Welch's t-test, Bonferroni-corrected significance, ranked output.

```python
import numpy as np
from scipy import stats

# (counts as in the heatmap section of Session 09)
symbols  = np.array(["ACTB","GAPDH","B2M","RPL13","TP53","CDKN1A",
                     "BAX","VEGFA","BCL2","MKI67","MYC","IL6"])
is_treat = np.array([False,False,False,True,True,True])

# per-gene means, fold-change, t-test, p-value
ctrl  = counts[:, ~is_treat]
treat = counts[:,  is_treat]
ctrl_mu  = ctrl.mean(axis=1)
treat_mu = treat.mean(axis=1)
log2_fc  = np.log2((treat_mu + 1) / (ctrl_mu + 1))

t, p = stats.ttest_ind(treat, ctrl, axis=1, equal_var=False)
# vectorized — t and p are length-12 arrays

# Bonferroni
m       = len(symbols)
alpha   = 0.05
p_adj   = np.minimum(p * m, 1.0)
sig     = p_adj < alpha

order = np.argsort(p)
for i in order:
    flag = "**" if sig[i] else "  "
    print(f"{flag} {symbols[i]:6s}  log2FC={log2_fc[i]:+.2f}  "
          f"t={t[i]:+8.2f}  p={p[i]:.2e}  p_adj={p_adj[i]:.2e}")
```

*Expected:* every gene we have flagged on biology grounds (TP53, CDKN1A, BAX, VEGFA, BCL2, MKI67, MYC) reaches Bonferroni significance with very small p-values. The four housekeeping genes (ACTB, GAPDH, B2M, RPL13) do not, because their replicate-level numbers are essentially identical. IL6 — the deliberately noisy gene — sits in between: a modest fold-change with replicate variance that prevents a confident call. *That is exactly the lesson*: a model that cannot tell IL6 apart from the cleaner signals is a model that has not earned trust.

---

## ⚡ Biotech application

The full DE pipeline assembled in this session — fold-change + variance + t-test + multiple-testing correction — is the *minimum viable* analysis. Real production tools (DESeq2, edgeR, limma-voom) replace the t-test with a Negative-Binomial-based test and use empirical shrinkage to stabilize per-gene dispersion estimates. The interpretation layer — "p-value is not a posterior", "correct for multiple testing", "report effect size *and* uncertainty" — is identical. The capstone in Session 12 produces a ranked, corrected candidate list using exactly the operations above.

---

## ⚠️ Common pitfalls

> ⚠️ **`ddof=0` vs `ddof=1`.** Use `ddof=1` for sample variance on replicates. NumPy defaults to `ddof=0`; Pandas defaults to `ddof=1`. Mixing them gives subtly different numbers.

> ⚠️ **A p-value is not P(null is true).** It is P(data | null). Conflating them is the most common over-claim.

> ⚠️ **Sample of size 2.** You cannot estimate variance from two values. Three is the absolute floor; five-plus is much better.

> ⚠️ **One test, one alpha — many tests, corrected alpha.** Reporting raw p-values across many genes without correction inflates the false-positive rate enormously.

> ⚠️ **Assuming Normality of raw counts.** RNA-seq counts are skewed and overdispersed. Either log-transform with a pseudocount, or use a count-aware test (Negative Binomial).

> ⚠️ **Confusing technical and biological replicates.** Two libraries from the same sample are *technical* replicates — they undersell biological variation. Three samples from three different mice are *biological* replicates — what most experiments need.

---

## ✍ Practice exercises

Use the full `counts`, `symbols`, `is_treat` arrays from the worked example. Solutions follow.

1. **(easy)** Compute mean, variance (`ddof=1`), and standard deviation of TP53's six counts. Also compute its median and IQR using `np.quantile`.
2. **(easy)** For TP53 only, compute the standard error of the mean of the three treated samples.
3. **(medium)** Build a (12, 2) array of `(mean, variance)` for every gene under the *treated* condition. Print the gene with the largest variance-to-mean ratio (dispersion proxy). Confirm it is IL6.
4. **(medium-hard)** Compute a Welch's t-statistic for TP53 control vs treated *by hand* using the formula in the t-test section. Confirm it matches `scipy.stats.ttest_ind(..., equal_var=False)`.
5. **(harder)** Run Welch's t-test for all 12 genes (use vectorized `stats.ttest_ind` over `axis=1`). Apply Bonferroni correction at α = 0.05. Print a sorted summary with `symbol`, `log2_fc`, raw `p`, and `p_adj`. Verify that exactly the seven "non-housekeeping, non-noisy" genes pass.

---

### 🔓 Solutions

```python
import numpy as np
from scipy import stats
# (counts, symbols, is_treat as in the worked example)

# 1.
tp53 = counts[4]
print(tp53.mean(), tp53.var(ddof=1), tp53.std(ddof=1))
print(np.median(tp53), np.quantile(tp53, 0.75) - np.quantile(tp53, 0.25))

# 2.
tp53_treat = tp53[3:]
se = tp53_treat.std(ddof=1) / np.sqrt(len(tp53_treat))
print(se)                       # small — about 11.5

# 3.
treat = counts[:, is_treat]
mu    = treat.mean(axis=1)
var   = treat.var(axis=1, ddof=1)
disp  = var / mu
i_max = int(disp.argmax())
print(symbols[i_max], round(float(disp[i_max]), 3))   # IL6

# 4.
ctrl  = counts[4, ~is_treat]
treatv = counts[4,  is_treat]
m1, m2 = treatv.mean(), ctrl.mean()
s1, s2 = treatv.var(ddof=1), ctrl.var(ddof=1)
n1, n2 = len(treatv), len(ctrl)
t_hand = (m1 - m2) / np.sqrt(s1/n1 + s2/n2)
t_lib, _ = stats.ttest_ind(treatv, ctrl, equal_var=False)
print(round(t_hand, 4), round(t_lib, 4))    # match

# 5.
ctrl  = counts[:, ~is_treat]
treat = counts[:,  is_treat]
t, p = stats.ttest_ind(treat, ctrl, axis=1, equal_var=False)
log2_fc = np.log2((treat.mean(1) + 1) / (ctrl.mean(1) + 1))

m = len(symbols); alpha = 0.05
p_adj = np.minimum(p * m, 1.0)
order = np.argsort(p)
for i in order:
    flag = "**" if p_adj[i] < alpha else "  "
    print(f"{flag} {symbols[i]:6s}  log2FC={log2_fc[i]:+.2f}  "
          f"p={p[i]:.2e}  p_adj={p_adj[i]:.2e}")
```

Expect the seven "interesting" genes (TP53, CDKN1A, BAX, VEGFA, BCL2, MKI67, MYC) to pass Bonferroni; the four housekeeping genes and IL6 to fail — confirming the model can separate signal from both *no change* and *noise*.

---

## 🔑 Key takeaways

- Mean and variance summarize a batch of values; use `ddof=1` for sample variance on replicates.
- Three distributions account for most of biotech: Normal (continuous, symmetric), Poisson (counts with mean=variance), Negative Binomial (counts with overdispersion, the RNA-seq workhorse).
- Standard error scales as `σ / sqrt(n)` — to halve uncertainty, quadruple replicates.
- A p-value is `P(data | null)`, not `P(null | data)`. Bayes is the bridge between the two — but `P(H)` is needed to cross it.
- Welch's t-test is the simplest credible two-sample comparison; production RNA-seq tools replace it with Negative-Binomial-based tests.
- Many tests demand a correction (Bonferroni for strict control, FDR for power-aware control). Always correct.
- A model that handles noisy genes (IL6) honestly is a model worth keeping.

---

## ➡️ Looking ahead

Session 12 — the **capstone** — assembles everything from Sessions 01–11 into a single, runnable, reproducible analysis pipeline on the same RNA-seq dataset, produces the figures, the ranked candidate list, and the short report that a real research model is expected to deliver.

---

[← Previous: Session 10](session-10-linear-algebra-intuition.md) | [Home](../README.md) | [Next → Session 12: Capstone — Biotech Modeling Workflow](session-12-capstone-biotech-modeling-workflow.md)
