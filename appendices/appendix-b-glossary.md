[⬅ Prev: Appendix A — Environment Setup](appendix-a-environment-setup.md) | [🏠 Home](../README.md) | [Next: Appendix C — Dataset Reference ➡](appendix-c-rnaseq-dataset-reference.md)

---

# Appendix B — Glossary

Every term the guide defines on first use, collected in one alphabetical table for quick lookup. The **First used** column links to the session where the term is introduced in context.

The glossary is intentionally a single sortable table rather than separate sections — finding a term should take one Ctrl+F, not a hunt across three pages. Where a term has both a colloquial and a precise meaning, the precise meaning is given.

---

## 📑 Master glossary

| Term | Definition | First used |
|------|------------|------------|
| **Argument** | A value passed to a function when it is called. Distinct from a *parameter* (the name in the function's definition). | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Attribute** | A value stored on an object, accessed with dot notation (`exp.counts`). | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Axis** | A direction along which a NumPy array can be reduced. For a 2D array, `axis=0` runs down rows (per column), `axis=1` runs across columns (per row). | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Bayes' rule** | The formula `P(H \| D) = P(D \| H) · P(H) / P(D)`, relating the probability of a hypothesis given data to the probability of data given the hypothesis. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Biological replicate** | A separately prepared biological sample (different organism, dish, or culture). Captures the biological variability the study is supposed to generalize over. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Bonferroni correction** | A simple multiple-testing correction that multiplies each p-value by the number of tests (capped at 1). Conservative but easy to defend. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Bool** | A Python type with exactly two values, `True` and `False`. Used for conditions and masks. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **Boolean indexing** | Selecting elements of a NumPy array or Pandas object using a same-shaped boolean mask. | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Broadcasting** | NumPy's rule for operating on arrays of compatible-but-different shapes by implicitly stretching size-1 dimensions to match. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **Class** | A blueprint that defines the attributes and methods of a kind of object. Calling the class (`Experiment(...)`) creates an *instance*. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Comprehension** | Compact syntax for building a list, set, or dict from an iterable, e.g. `[g.upper() for g in genes]`. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Composition** | Building a complex object by holding other objects as attributes (an `Experiment` *has-a* `counts` table). The usual alternative to inheritance. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Conditional probability** | `P(A \| B)`, the probability of event A given that event B has occurred. The bridge to Bayes' rule. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Control flow** | The constructs that determine which lines of code run — `if`, `for`, `while`, `break`, `continue`, function returns. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **Cosine similarity** | The cosine of the angle between two vectors — `(a · b) / (\|\|a\|\| \|\|b\|\|)`. Ranges from -1 (opposite) to +1 (identical direction). | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Count matrix** | A table where rows are genes, columns are samples, and each cell is the integer number of reads assigned to that gene in that sample. The central data structure of bulk RNA-seq. | [`data/`](../data/rnaseq_counts.md) |
| **CPM (counts per million)** | A library-size-normalized count: `c / library_size · 10^6`. Makes samples comparable when their total read depth differs. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **DataFrame** | A Pandas two-dimensional labeled table. Like an Excel sheet with a row index and named columns. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **`ddof`** | Pandas/NumPy keyword controlling the denominator in variance / std calculations. `ddof=0` divides by N (population); `ddof=1` divides by N−1 (sample, the default in Pandas). | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Differential expression (DE)** | The observation that a gene's expression differs significantly between two conditions. The headline output of an RNA-seq analysis. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Dict** | Python's mapping type — an unordered collection of key→value pairs with O(1) average lookup. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Distribution** | A description of how often each possible value of a variable occurs. Counts are often modeled as Poisson or Negative Binomial. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Dot product** | The sum of element-wise products of two vectors of equal length, `a·b = Σ aᵢ bᵢ`. Geometrically the projection of one vector onto another (times their lengths). | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Dtype** | The data type of a NumPy array's elements (e.g. `int64`, `float64`). All elements share one dtype. | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Dunder method** | A method whose name is wrapped in double underscores (`__init__`, `__repr__`, `__len__`). Defines how an object behaves with Python's syntax (`len(x)`, `x + y`). | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Effect size** | A magnitude-of-difference measure, separate from significance. For DE work, the log2 fold-change is the effect size; the p-value is the significance. | [Session 12](../sessions/session-12-capstone-biotech-modeling-workflow.md) |
| **`Experiment`** | The guide's custom class (Session 04) that bundles a count matrix with its sample and gene metadata and exposes pipeline methods. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Fancy indexing** | Selecting elements of a NumPy array by passing an integer array of positions (`X[[0, 3, 5]]`). | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **FDR (false discovery rate)** | The expected fraction of declared "hits" that are actually nulls. Benjamini–Hochberg is the standard FDR-controlling procedure. Less conservative than Bonferroni. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Figure** | The top-level Matplotlib container — one window or one saved file. May contain multiple Axes. | [Session 09](../sessions/session-09-matplotlib-visualization.md) |
| **Float** | A Python type for non-integer real numbers (`3.14`, `1e-6`). Internally double-precision (64-bit). | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **Fold change** | The ratio of expression between two conditions, often reported as `log2(treated / control)` so that doubling is `+1` and halving is `-1`. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **Function** | A reusable, named block of code that takes arguments and returns a value. The unit of modular code in Python. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **`groupby`** | The Pandas operation that splits a DataFrame by the unique values of one or more columns, applies a function to each group, and combines the results. The "split-apply-combine" pattern. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Hashable** | An object whose value is fixed enough that it can be used as a dict key or in a set. Immutable types (str, int, tuple of hashables) are hashable; lists are not. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Heatmap** | A 2D matrix rendered as a colored grid, with color encoding the cell value. Standard for showing gene-expression matrices at a glance. | [Session 09](../sessions/session-09-matplotlib-visualization.md) |
| **Hit** | In a DE table, a gene that meets both an effect-size threshold and a corrected-significance threshold. The "interesting" rows of the result. | [Session 12](../sessions/session-12-capstone-biotech-modeling-workflow.md) |
| **Housekeeping gene** | A gene whose expression is expected to be roughly constant across conditions (ACTB, GAPDH, B2M, RPL13). Useful as a negative control. | [`data/`](../data/rnaseq_counts.md) |
| **Immutable** | Cannot be modified after creation (strings, tuples, ints). The opposite is *mutable* (lists, dicts, sets). | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Index** | (Pandas) The row labels of a Series or DataFrame. Distinct from a column. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **Indexing** | Accessing an element of a container by position (lists, arrays) or label (dicts, DataFrames). | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Inheritance** | An OOP mechanism where one class derives from another, gaining its attributes and methods. The guide uses composition over inheritance. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Instance** | A specific object created from a class (`exp = Experiment(...)` is an instance of `Experiment`). | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Int** | Python's arbitrary-precision integer type. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **`iloc`** | Pandas integer-position-based selector: `df.iloc[0, 2]` is row 0, column 2. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **Keyword argument** | An argument passed by name (`f(x=3)`) rather than by position. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **LEGB** | Python's name-lookup order: Local → Enclosing → Global → Built-in. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Library size** | The total number of reads in a sample, `Lⱼ = Σᵢ cᵢⱼ`. The first thing to normalize away. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **List** | Python's ordered mutable sequence type. Square brackets, e.g. `[1, 2, 3]`. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **`loc`** | Pandas label-based selector: `df.loc["TP53", "treat_1"]` is the row labeled `TP53`, column `treat_1`. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **Log2 fold-change** | `log₂(treated_mean / control_mean)` — sign-symmetric effect size on a multiplicative scale. `+1` = doubled, `-1` = halved. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **Long format** | A tidy-data layout where each observation is one row, with columns naming the variables. The opposite of *wide format*. `pd.melt` converts wide → long. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Matrix** | A 2D array; in NumPy, an `ndarray` with `ndim == 2`. The count matrix is genes × samples. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Matrix multiplication** | `A @ B` — shape `(m,k) @ (k,n) → (m,n)`. Each output entry is a dot product of a row of A with a column of B. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Mean** | The arithmetic average. For a Series or array, `.mean()` reduces along the chosen axis. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **`melt`** | Pandas operation that converts wide format to long format by unpivoting one or more columns. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Merge / join** | Combining two DataFrames row-by-row on a shared key (`pd.merge`). `validate=` catches one-to-many surprises. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Method** | A function defined on a class, called via dot notation on an instance (`exp.gene_row("TP53")`). | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Missing data** | Values absent from a table, represented as `NaN` (a float "not a number"). Pandas treats `NaN` specially in arithmetic and reductions. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Module** | A `.py` file (or package directory) you can `import` to reuse its definitions. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Mutable** | An object whose contents can be changed after creation (lists, dicts, sets, ndarrays). The opposite of *immutable*. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **`NaN`** | "Not a number" — IEEE-754 sentinel value Pandas uses for missing data. `NaN != NaN`, so always test with `isna()`. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **`ndarray`** | NumPy's N-dimensional array type. The core data structure of NumPy. | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **`ndim`** | The number of dimensions of an `ndarray` (1 for a vector, 2 for a matrix). | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Negative Binomial** | A discrete distribution like a Poisson but with an extra dispersion parameter that allows variance > mean. The right model for biological-replicate RNA-seq counts. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Normal distribution** | The bell-shaped distribution, defined by mean and standard deviation. Often a reasonable approximation for log-transformed expression. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Normalization** | Any transformation that makes samples or features more comparable. Library-size normalization (CPM) is the simplest example. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **Object** | Any value in Python, including primitive types — everything has attributes and methods. In OOP, the result of instantiating a class. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **OO API** (Matplotlib) | The object-oriented Matplotlib interface using `Figure` and `Axes` objects directly. Preferred over the `plt.plot` "state-machine" interface for anything non-trivial. | [Session 09](../sessions/session-09-matplotlib-visualization.md) |
| **`@` operator** | NumPy's matrix-multiplication operator: `A @ B`. Equivalent to `np.matmul(A, B)`. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Parameter** | A name in a function's definition (`def f(x):` — `x` is the parameter). Filled in by *arguments* when the function is called. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **PCA** | Principal Component Analysis — a linear dimensionality-reduction technique that finds axes of greatest variance in a dataset. Often computed via SVD. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **`pivot` / `pivot_table`** | Pandas operations that turn long-format data into wide format. `pivot_table` aggregates duplicates; `pivot` does not. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Pipeline** | A sequence of single-purpose transformations from raw data to final result, with defined inputs and outputs at each step. The shape of every real analysis. | [Session 12](../sessions/session-12-capstone-biotech-modeling-workflow.md) |
| **Poisson distribution** | A discrete distribution where `variance == mean`. A first-order model for read counts under purely technical noise. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Positional argument** | An argument passed by position rather than by name (`f(3)` vs `f(x=3)`). | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Pseudocount** | A small constant (often 1) added before taking a log or ratio, to avoid `log(0)` and tame ratios of very small numbers. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **p-value** | The probability of observing data at least as extreme as what was seen, *assuming* the null hypothesis is true. Not the probability that the null is true. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Quantile** | A value below which a given fraction of the data falls. The 0.5 quantile is the median; the 0.25 and 0.75 quantiles are the lower and upper quartiles. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Reduction** | An operation that collapses an array along one or more axes — sum, mean, std, max, etc. | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Replicate** | A repeated measurement of the "same" thing under the same condition. May be technical (same biological sample, re-measured) or biological (different biological sample). | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **RNA-seq** | High-throughput sequencing of RNA, used to quantify gene expression across the transcriptome. The data type of the guide's recurring example. | [`data/`](../data/rnaseq_counts.md) |
| **Sample** (statistics) | A finite set of observations drawn from a population. Distinct from the biological meaning below. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Sample** (biology) | One column of the count matrix — one library prepared and sequenced. The guide has six: three control, three treated. | [`data/`](../data/rnaseq_counts.md) |
| **Sanity check** | A cheap test (an `assert`, an `.shape` print, a known row) that confirms the data at a pipeline step still looks like what you think. | [Session 12](../sessions/session-12-capstone-biotech-modeling-workflow.md) |
| **Scope** | The region of code where a name is visible. Python uses LEGB lookup. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Script** | A `.py` file run from the terminal. The unit of execution outside notebooks. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **`self`** | The conventional name for the first argument of an instance method — the instance itself. | [Session 04](../sessions/session-04-classes-and-oop.md) |
| **Series** | A Pandas one-dimensional labeled array — one column of a DataFrame. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **Set** | Python's unordered collection of unique hashable elements. Supports `\|`, `&`, `-` for union, intersection, difference. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Shape** | The tuple of dimensions of an `ndarray` (`(12, 6)` for the count matrix). | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Slicing** | Extracting a sub-range of a sequence or array using `start:stop:step` notation. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **Split-apply-combine** | The three-step pattern behind `groupby`: split rows by a key, apply a function to each group, combine the results into one table. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |
| **Standard deviation** | The square root of variance. Same units as the data. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Standard error (SE)** | The standard deviation of a sample statistic. For the sample mean, `SE = σ / √n`. Shrinks as `n` grows. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **`str`** | Python's text type. Strings are immutable sequences of Unicode characters. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **SVD** | Singular Value Decomposition — factorizes any matrix as `U Σ Vᵀ`. The numerical backbone of PCA. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Technical replicate** | A repeated measurement of the same biological sample (same RNA, re-prepared / re-sequenced). Captures only technical noise, not biological variability. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Tidy data** | A layout where each variable is a column, each observation is a row, and each type of observational unit is a table. The format Pandas tools assume. | [Session 07](../sessions/session-07-pandas-foundations.md) |
| **Tuple** | Python's ordered immutable sequence. Round brackets, e.g. `(1, 2, 3)`. Hashable when its elements are. | [Session 02](../sessions/session-02-core-data-structures.md) |
| **t-test** | A statistical test for whether two group means differ. *Welch's* t-test does not assume equal variances and is the default in this guide. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Type hint** | An annotation like `def f(x: int) -> str:` that documents the expected types. Not enforced at runtime; checkable with `mypy`. | [Session 03](../sessions/session-03-functions-and-modular-code.md) |
| **Variable** | A name bound to a value. In Python, names are references to objects; assignment binds the name to a new object. | [Session 01](../sessions/session-01-python-setup-and-basics.md) |
| **Variance** | The average squared distance from the mean. `var = mean((x - mean(x))²)`. Use `ddof=1` for unbiased sample variance. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **Vector** | A 1D array — an ordered list of numbers. Geometrically a point or arrow in n-dimensional space. | [Session 10](../sessions/session-10-linear-algebra-intuition.md) |
| **Vectorization** | Replacing an explicit Python loop with a single array expression. Often 10–100× faster and easier to read. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **View** vs **copy** | A NumPy *view* shares memory with the original array; writing to it changes both. A *copy* is independent. `.copy()` forces a copy. | [Session 05](../sessions/session-05-numpy-fundamentals.md) |
| **Virtual environment** | An isolated Python install per project, created with `python -m venv .venv`. Keeps each project's package versions independent. | [Appendix A](appendix-a-environment-setup.md) |
| **Volcano plot** | A scatter plot with log2 fold-change on the x-axis and `-log10(p)` on the y-axis. The standard one-glance summary of a DE analysis. | [Session 09](../sessions/session-09-matplotlib-visualization.md) |
| **Welch's t-test** | A t-test that does not assume the two groups have the same variance. The right default for biological data. | [Session 11](../sessions/session-11-probability-and-statistics.md) |
| **`np.where`** | NumPy's element-wise conditional: `np.where(cond, a, b)` returns `a` where `cond` is True, `b` elsewhere. | [Session 06](../sessions/session-06-numpy-broadcasting-and-vectorization.md) |
| **Wide format** | A table layout where each row is a unit and each column is a measurement of one variable across conditions. The opposite of *long format*. | [Session 08](../sessions/session-08-pandas-data-wrangling.md) |

---

## 🔁 How this glossary is meant to be used

> 📘 **Three uses, in decreasing frequency.**
>
> 1. **Mid-session lookup.** While reading a session, click an unfamiliar term's link or Ctrl+F here.
> 2. **Pre-session refresher.** Before starting a session, scan the terms tagged for that session.
> 3. **Post-guide consolidation.** After finishing, read the glossary end-to-end — if any entry doesn't ring a bell, re-read its source session.

Many of these terms have richer definitions in the wider literature. The definitions here are the ones the guide relies on; treat them as operational shorthand, not as final authorities.

---

[⬅ Prev: Appendix A — Environment Setup](appendix-a-environment-setup.md) | [🏠 Home](../README.md) | [Next: Appendix C — Dataset Reference ➡](appendix-c-rnaseq-dataset-reference.md)
