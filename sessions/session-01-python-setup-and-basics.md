[← Previous: Dataset](../data/rnaseq_counts.md) | [Home](../README.md) | [Next → Session 02: Core Data Structures](session-02-core-data-structures.md)

# Session 01 — Python Setup & Basics

> ⏱ **Estimated time:** ~90 min · **Prerequisites:** none · **Target word count:** ~2,500

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Getting Python running](#-getting-python-running)
4. [Variables and assignment](#-variables-and-assignment)
5. [Scalar types](#-scalar-types)
6. [Operators](#-operators)
7. [Control flow](#-control-flow)
8. [Reading error messages](#-reading-error-messages)
9. [Worked example — first gene-level summary](#-worked-example--first-gene-level-summary)
10. [Biotech application](#-biotech-application)
11. [Common pitfalls](#-common-pitfalls)
12. [Practice exercises](#-practice-exercises)
13. [Solutions](#-solutions)
14. [Key takeaways](#-key-takeaways)
15. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Every quantitative move you will eventually make on the RNA-seq matrix — normalize, compare, classify, test — bottoms out in the same primitive acts: *assigning a number to a name*, *deciding whether one number is larger than another*, *repeating an operation across a list of values*. The model you are building is, viewed up close, an enormous stack of these tiny moves. If they feel awkward, the whole pipeline above them will too. This session makes them automatic.

The smallest legitimate analysis we can do on our dataset is: pick one gene (say `TP53`), take its six counts, and produce a one-line summary. By the end of this session, you will write a script that does exactly that. Everything else in the guide is, in some sense, a scaling-up of this same idea.

---

## 🎯 Learning objectives

1. Get a Python interpreter running and execute a short script.
2. Use variables and the four core scalar types: `int`, `float`, `str`, `bool`.
3. Use arithmetic, comparison, and logical operators with confidence.
4. Control execution flow with `if` / `elif` / `else`, `for`, and `while`.
5. Read a Python error message well enough to find the source line and the cause.
6. Produce a basic numeric summary of one gene's expression values.

---

## 🛠 Getting Python running

You only need three things to follow this guide: an installed Python interpreter (version 3.10 or newer), the ability to run a `.py` script or a Jupyter notebook, and an editor (VS Code is a fine default). The full step-by-step install lives in **Appendix A — Environment Setup**; this session assumes you have completed that or are willing to skip ahead to it briefly. Once installed, the smallest possible check is:

```python
print("hello, expression matrix")
```

Save the line in a file called `hello.py` and run `python hello.py` from a terminal in the same folder. If you see the message printed back, you are ready. If you see an error, that is also fine — the [Reading error messages](#-reading-error-messages) section below is exactly for that.

> 📘 **Script vs. notebook.** A *script* is a `.py` file Python runs top-to-bottom in one go. A *notebook* (`.ipynb`) is an interactive document of *cells* you run in any order, with output displayed inline. For this guide, either works. Notebooks are friendlier for exploration; scripts are friendlier for re-running a pipeline. We will use script-style code blocks throughout for portability.

---

## 🧷 Variables and assignment

A **variable** is just a name bound to a value. The `=` symbol *binds the name on the left to the value on the right* — it is not an equation.

```python
tp53_ctrl_1 = 320
tp53_treat_1 = 980
```

Now `tp53_ctrl_1` refers to the integer 320. You can reassign at any time:

```python
tp53_ctrl_1 = 322   # corrected the value
```

Two conventions worth adopting immediately:

- **Snake_case** for variable names — lowercase with underscores. `tp53_ctrl_1`, not `TP53CtrlOne`.
- **Descriptive but compact.** `x` is fine for a throwaway loop counter; for a count value, `count` or `tp53_ctrl_1` carries far more meaning when you re-read the code next week.

> 📘 **Variable.** A name that refers to a value in memory. Reassignment changes what the name refers to; it does not change the old value in place.

---

## 🔢 Scalar types

Four built-in scalar types account for nearly everything in this session.

| Type | Meaning | Example | Where it shows up in our data |
|------|---------|---------|------------------------------|
| `int` | integer | `320` | raw read counts |
| `float` | real number | `4.56` | normalized counts, fold-changes |
| `str` | string of characters | `"TP53"` | gene symbols, sample IDs |
| `bool` | truth value | `True`, `False` | results of comparisons (e.g., "is treated mean > control mean?") |

You can ask Python what type a value is with the `type()` function:

```python
type(320)        # <class 'int'>
type(4.56)       # <class 'float'>
type("TP53")     # <class 'str'>
type(320 > 4)    # <class 'bool'>
```

A common surprise: an integer and a float that *look* equal are still different types.

```python
320 == 320.0     # True   — values compare equal
type(320) == type(320.0)   # False  — but types differ
```

This will matter the moment we move from raw integer counts to normalized floats in Session 06.

---

## ➗ Operators

Three families: arithmetic, comparison, logical.

### Arithmetic

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `+` `-` `*` | add, subtract, multiply | `980 - 320` | `660` |
| `/` | true division (always float) | `980 / 320` | `3.0625` |
| `//` | floor division | `980 // 320` | `3` |
| `%` | remainder | `980 % 320` | `20` |
| `**` | power | `2 ** 10` | `1024` |

Two operators do biological work for us right now: `-` (signed change in counts) and `/` (fold-change ratio).

```python
tp53_ctrl  = 320
tp53_treat = 980

abs_change = tp53_treat - tp53_ctrl    # 660
fold_change = tp53_treat / tp53_ctrl   # 3.0625
```

### Comparison

`==`, `!=`, `<`, `>`, `<=`, `>=`. Each returns a `bool`.

```python
tp53_treat > tp53_ctrl     # True
fold_change >= 2.0         # True  — common "interesting" threshold
```

> ⚠️ **`=` vs. `==`.** Single `=` *assigns*; double `==` *compares*. Mixing them is the single most common beginner bug. `if x = 5:` is a syntax error; `if x == 5:` is a comparison.

### Logical

`and`, `or`, `not` — combine booleans into compound conditions.

```python
is_up   = fold_change >= 2.0
is_real = abs_change >= 100      # ignore tiny absolute moves

interesting = is_up and is_real  # True
```

Reading the last line aloud — *"interesting if it's up AND the absolute change is real"* — is how you should mentally translate logical expressions.

---

## 🔁 Control flow

Code does not have to run top-to-bottom. The three structures below decide *what runs next*.

### `if` / `elif` / `else`

```python
fold_change = 3.06

if fold_change >= 2.0:
    direction = "up"
elif fold_change <= 0.5:
    direction = "down"
else:
    direction = "flat"

print(direction)   # up
```

Notice the **indentation** (4 spaces). Python uses indentation, not braces, to mark blocks. Inconsistent indentation is a syntax error.

> 📘 **Block.** A group of statements indented under a control statement (`if`, `for`, `while`, `def`, etc.). The indentation defines the block's boundary.

### `for`

A `for` loop walks through the items of any *iterable* (we will define that more carefully in Session 02). For now, a Python list `[ ... ]` is enough.

```python
tp53_all = [320, 305, 315, 980, 1020, 1005]

for count in tp53_all:
    print(count)
```

This prints each count on its own line. The variable `count` is rebound to each list item in turn.

### `while`

A `while` loop runs as long as a condition is true. Useful when you do not know in advance how many iterations you need.

```python
n = 1
total = 0
while total < 1000:
    total += n     # shorthand for total = total + n
    n += 1
```

For RNA-seq summaries, `for` is usually what you want — you almost always know the data you are iterating over.

### `break` and `continue`

`break` exits the loop immediately; `continue` skips to the next iteration. Often combined with `if`.

```python
for count in tp53_all:
    if count < 100:
        continue       # skip near-zero counts
    if count > 5000:
        break          # stop entirely if a value looks suspicious
    print(count)
```

---

## 🧯 Reading error messages

Python tracebacks look intimidating; they are actually generous. Read them **bottom-up**.

```python
counts = [320, 305, 315, 980, 1020, 1005]
print(counts / 6)
```

Running this produces:

```
Traceback (most recent call last):
  File "demo.py", line 2, in <module>
    print(counts / 6)
TypeError: unsupported operand type(s) for /: 'list' and 'int'
```

The last line is the diagnosis: `TypeError: unsupported operand type(s) for /: 'list' and 'int'` — Python is saying *you tried to divide a list by an integer, and that is not defined.* The line above tells you *where* — `line 2` in `demo.py`, in the expression `counts / 6`. From there, the fix is obvious: divide the *sum* by the count, not the list itself.

Three errors you will see often early on:

| Error | Means | Typical cause |
|-------|-------|---------------|
| `NameError` | name not defined | typo, or used before assignment |
| `TypeError` | wrong type for the operation | mixing `str` and `int`, dividing a list, etc. |
| `IndentationError` | inconsistent indentation | mixing tabs and spaces, or a stray indent |

---

## 🧪 Worked example — first gene-level summary

Here is the full script promised in the opening. It uses **only** the constructs introduced so far.

```python
# Six counts for TP53 across samples ctrl_1..3, treat_1..3
tp53 = [320, 305, 315, 980, 1020, 1005]

# Split by hand into control and treated (a list-slice trick we'll formalize in Session 02)
ctrl  = tp53[0:3]      # [320, 305, 315]
treat = tp53[3:6]      # [980, 1020, 1005]

# Sums and means using only the basics
ctrl_mean  = (ctrl[0]  + ctrl[1]  + ctrl[2])  / 3
treat_mean = (treat[0] + treat[1] + treat[2]) / 3

fold_change = treat_mean / ctrl_mean
abs_change  = treat_mean - ctrl_mean

if fold_change >= 2.0 and abs_change >= 100:
    verdict = "interesting (up)"
elif fold_change <= 0.5 and abs_change <= -100:
    verdict = "interesting (down)"
else:
    verdict = "flat"

print("gene: TP53")
print("control mean :", ctrl_mean)
print("treated mean :", treat_mean)
print("fold-change  :", fold_change)
print("verdict      :", verdict)
```

*Expected output (last four lines):* control mean `313.33…`, treated mean `1001.66…`, fold-change `~3.20`, verdict `interesting (up)`.

That is a complete miniature analysis: load values, compute summaries, apply a decision rule, report the result. The Session 12 capstone is structurally the same — just running over all 12 genes instead of one.

---

## ⚡ Biotech application

The script above is the **smallest plausible piece** of a differential-expression model. A research-grade pipeline replaces hand-coded indices with proper data structures (Session 02), replaces the loop-free arithmetic with vectorized math (Sessions 05–06), and replaces the rough `>= 2.0` threshold with a probability-weighted call (Session 11). But the skeleton — *compute a summary per gene, decide whether it changed* — is already here. Make sure the skeleton feels solid before you let larger libraries dress it up.

---

## ⚠️ Common pitfalls

> ⚠️ **`=` vs `==`.** Already mentioned, worth repeating: assignment vs. comparison.

> ⚠️ **Integer division surprise.** In Python 3, `5 / 2` is `2.5` (float). If you actually want an integer, use `//`. Some other languages return `2`; Python does not.

> ⚠️ **String vs. number.** `"320"` (string) and `320` (int) are different. `"320" + 5` is a `TypeError`. When reading data from files later, *everything* arrives as strings until you convert it.

> ⚠️ **Mixing tabs and spaces.** Pick one (use spaces — the convention is four). Editors that auto-indent usually do the right thing.

> ⚠️ **Off-by-one in slices.** `tp53[0:3]` includes indices 0, 1, 2 but *not* 3. The end is exclusive. We will see this everywhere.

---

## ✍ Practice exercises

Use the counts from our dataset. Solutions follow.

1. **(easy)** Define three variables for the control counts of `BAX` (280, 295, 270) and print their mean.
2. **(easy)** Given a fold-change `fc`, write an `if/elif/else` block that prints `"up"` if `fc >= 2.0`, `"down"` if `fc <= 0.5`, and `"flat"` otherwise. Test with `fc = 0.36` (the BCL2 case).
3. **(medium)** The six counts of `MKI67` are `[1850, 1900, 1820, 560, 580, 545]`. Compute the mean of all six with a `for` loop (no `sum()`), then print each value along with whether it is above or below the mean.
4. **(medium)** Compute fold-change for `TP53` (mean of `[320, 305, 315]` vs `[980, 1020, 1005]`) and for `BCL2` (mean of `[605, 590, 620]` vs `[220, 240, 210]`). Print whichever has the larger **absolute** deviation from 1.0.
5. **(harder)** Iterate over `MKI67`'s six counts. Print only the values at **odd indices** (1, 3, 5). Use `continue` to skip the others. Inside the loop, if you encounter any value below 100, exit the loop entirely with `break`.

---

### 🔓 Solutions

```python
# 1.
b1, b2, b3 = 280, 295, 270
mean_bax_ctrl = (b1 + b2 + b3) / 3
print(mean_bax_ctrl)     # 281.6666...

# 2.
fc = 0.36
if fc >= 2.0:
    print("up")
elif fc <= 0.5:
    print("down")
else:
    print("flat")
# -> down

# 3.
mki67 = [1850, 1900, 1820, 560, 580, 545]
total = 0
for c in mki67:
    total += c
mean = total / len(mki67)        # len() returns list length
for c in mki67:
    label = "above" if c > mean else "below"
    print(c, label)

# 4.
tp53_fc = 1001.666 / 313.333     # ~3.20
bcl2_fc = 223.333  / 605.0       # ~0.369
tp53_dev = abs(tp53_fc - 1.0)    # ~2.20
bcl2_dev = abs(bcl2_fc - 1.0)    # ~0.63
print("TP53" if tp53_dev > bcl2_dev else "BCL2")   # TP53

# 5.
mki67 = [1850, 1900, 1820, 560, 580, 545]
for i in range(len(mki67)):
    if i % 2 == 0:
        continue              # skip even indices (0, 2, 4)
    if mki67[i] < 100:
        break                 # would exit, but no value is < 100 here
    print(i, mki67[i])
```

`abs(...)` returns the absolute value. `range(n)` produces 0, 1, 2, …, n-1 — useful when you need indices, not just values.

---

## 🔑 Key takeaways

- A variable is a name bound to a value; reassignment is cheap and common.
- Python's four core scalar types are `int`, `float`, `str`, `bool`. Counts are `int`; normalized values become `float`.
- Comparison operators return `bool`; logical operators (`and`, `or`, `not`) combine booleans.
- `if`/`elif`/`else` chooses a branch; `for` walks an iterable; `while` runs until a condition fails. Indentation is mandatory and meaningful.
- Read error tracebacks bottom-up: the last line is the diagnosis, the lines above it locate the cause.
- A *complete* mini-analysis — load, summarize, decide, report — is already within reach with nothing but the basics.

---

## ➡️ Looking ahead

Session 02 promotes the scattered variables and hand-sliced lists of this session into **proper data structures** — lists, dictionaries, tuples, and sets — so the same gene-level summary scales naturally to all 12 genes of the dataset and beyond.

---

[← Previous: Dataset](../data/rnaseq_counts.md) | [Home](../README.md) | [Next → Session 02: Core Data Structures](session-02-core-data-structures.md)
