[← Previous: Session 02](session-02-core-data-structures.md) | [Home](../README.md) | [Next → Session 04: Classes & OOP](session-04-classes-and-oop.md)

# Session 03 — Functions & Modular Code

> ⏱ **Estimated time:** ~90 min · **Prerequisites:** Sessions 01–02 · **Target word count:** ~2,700

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Defining a function](#-defining-a-function)
4. [Arguments — the five flavours](#-arguments--the-five-flavours)
5. [Return values](#-return-values)
6. [Scope — where names live](#-scope--where-names-live)
7. [Docstrings & type hints](#-docstrings--type-hints)
8. [Pure vs. side-effect functions](#-pure-vs-side-effect-functions)
9. [Organizing into modules](#-organizing-into-modules)
10. [Worked example — a tiny pipeline module](#-worked-example--a-tiny-pipeline-module)
11. [Biotech application](#-biotech-application)
12. [Common pitfalls](#-common-pitfalls)
13. [Practice exercises](#-practice-exercises)
14. [Solutions](#-solutions)
15. [Key takeaways](#-key-takeaways)
16. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

Session 01 wrote a small TP53 analysis as a single script. Session 02 organized the data into containers. Both still required copying the same arithmetic — mean, fold-change, classify — every time you wanted to apply it to another gene. That copying is where mistakes hide and where pipelines become unmaintainable.

A **function** is a named, reusable piece of behaviour: give it inputs, get an output, run it from anywhere. A research-grade model is mostly a small set of well-named functions, composed together. The discipline of "if you wrote this twice, make it a function" is what turns a notebook full of ad-hoc cells into something that can be re-run on next month's data without surprise.

---

## 🎯 Learning objectives

1. Define functions with positional, keyword, default, `*args`, and `**kwargs` parameters.
2. Return single and multiple values; understand `None` as the implicit return.
3. Reason about local, enclosing, and global scope (LEGB).
4. Write docstrings and basic type hints that double as inline documentation.
5. Split functions across files (`.py` modules) and import them.
6. Recognize **pure** functions and prefer them where possible.

---

## 🛠 Defining a function

The smallest legal function:

```python
def hello():
    print("hello")

hello()        # call the function -> prints "hello"
```

A function that takes input and *returns* output:

```python
def mean(values):
    return sum(values) / len(values)

mean([320, 305, 315])    # 313.33...
```

> 📘 **Function.** A reusable block of code, defined with `def`, that optionally takes inputs (parameters), runs a body, and optionally produces an output (`return`). Calling it with `()` runs the body.

Two vocabulary points worth getting right early:

- **Parameters** are the names listed in the `def` line. **Arguments** are the values you pass when you call.
- `def` *creates* a function and binds it to a name. The body runs only when the function is **called**.

---

## 🧷 Arguments — the five flavours

Python lets a single function accept several styles of input. They are easier to learn together than one at a time.

### 1. Positional

Matched by order:

```python
def fold_change(treated, control):
    return treated / control

fold_change(1001.67, 313.33)    # ≈ 3.20
```

### 2. Keyword

Matched by name, in any order:

```python
fold_change(control=313.33, treated=1001.67)   # same result
```

Keyword arguments are clearer at the call site, especially when there are many parameters.

### 3. Default values

A parameter gets a fallback if the caller omits it:

```python
def classify(fc, up_thresh=2.0, down_thresh=0.5):
    if fc >= up_thresh:
        return "up"
    if fc <= down_thresh:
        return "down"
    return "flat"

classify(3.2)                      # "up"
classify(3.2, up_thresh=4.0)       # "flat" — stricter cutoff
```

### 4. `*args` — variable positional arguments

Collects any extra positional arguments into a tuple:

```python
def total(*values):
    return sum(values)

total(320, 305, 315)            # 940
total(*[320, 305, 315])          # 940 — unpacks the list into args
```

### 5. `**kwargs` — variable keyword arguments

Collects any extra keyword arguments into a dict:

```python
def describe(symbol, **annotations):
    print(symbol, annotations)

describe("TP53", role="dna_damage", expected="up")
# TP53 {'role': 'dna_damage', 'expected': 'up'}
```

You will mostly use positional, keyword, and default arguments. `*args`/`**kwargs` matter when you write functions that forward arguments to other functions — common when you build pipelines.

### Parameter ordering rule

When you mix them in one function, the order must be: positional → `*args` → keyword-only → `**kwargs`.

```python
def f(a, b, *args, threshold=0.5, **kwargs):
    ...
```

---

## ↩️ Return values

`return` ends the function and produces a value.

```python
def summarize(values):
    return min(values), max(values), sum(values) / len(values)
```

Returning *multiple values* is just returning a tuple. Unpack at the call site:

```python
lo, hi, mu = summarize([320, 305, 315])
```

Functions without `return` (or with bare `return`) implicitly produce `None`:

```python
def shout(text):
    print(text.upper())     # no return — value is None

result = shout("tp53")      # prints TP53; result is None
```

> ⚠️ **`print` vs `return`.** Printing shows a value on screen; returning produces a value the caller can use. Pipelines need *returned* values. A function that only prints is a dead end.

---

## 🪟 Scope — where names live

Names defined inside a function are **local** to it. Names defined at the top of the file are **global** within that file. Python resolves a name using the **LEGB** rule:

> 📘 **LEGB.** Look up a name in this order: **L**ocal (current function) → **E**nclosing (any enclosing function) → **G**lobal (module level) → **B**uilt-in (`len`, `sum`, etc.).

```python
DEFAULT_THRESHOLD = 2.0          # global

def is_up(fc):
    cutoff = DEFAULT_THRESHOLD   # reads the global
    return fc >= cutoff
```

Assigning to a name inside a function creates a *new local* by default. To assign to the global from inside, you'd need `global cutoff` — but you almost never want this. Pass arguments and return values; do not rely on globals to communicate between functions.

```python
def bad_normalize(counts):
    DEFAULT_THRESHOLD = 0.0    # this is a NEW local — does not affect the global
```

---

## 🏷 Docstrings & type hints

A **docstring** is a string literal placed as the first statement of a function. It is the function's documentation.

```python
def fold_change(treated, control):
    """Return treated / control as a fold-change ratio."""
    return treated / control
```

**Type hints** annotate parameters and return type. They are *not* enforced by Python at runtime — they exist for readers and for tools like editors and `mypy`.

```python
def fold_change(treated: float, control: float) -> float:
    """Return treated / control as a fold-change ratio."""
    return treated / control
```

For containers, hint the element types (Python 3.9+ syntax):

```python
def mean(values: list[float]) -> float:
    """Arithmetic mean of a non-empty list of numbers."""
    return sum(values) / len(values)
```

In a research codebase the combination of a one-line docstring and accurate type hints earns its keep within a week of writing it.

---

## 🧼 Pure vs. side-effect functions

A **pure** function has two properties: its output depends only on its inputs, and it does not modify anything outside itself. Two calls with the same inputs always return the same output.

```python
def fold_change(treated, control):       # pure
    return treated / control
```

A function that *prints*, *writes a file*, *mutates a passed-in list*, or *reads global state* has **side effects**. Side effects are sometimes necessary — saving a figure, loading a file — but they are harder to test and harder to reason about. Push side effects to the edges of the pipeline; keep the core computations pure.

```python
def normalize(counts):                   # impure — mutates input
    total = sum(counts)
    for i in range(len(counts)):
        counts[i] = counts[i] / total    # caller's list is now changed
```

The pure version:

```python
def normalize(counts):                   # pure — returns a new list
    total = sum(counts)
    return [c / total for c in counts]
```

> 🔑 **Rule of thumb.** When in doubt, return a new value rather than mutating an input. Easier to debug, easier to reuse, easier to test.

---

## 📂 Organizing into modules

A **module** is just a `.py` file. Any names defined at the top level of that file can be imported elsewhere.

Imagine a folder containing:

```
project/
├── analysis.py
└── expression_utils.py
```

`expression_utils.py`:

```python
"""Reusable building blocks for differential expression."""

def mean(values: list[float]) -> float:
    return sum(values) / len(values)

def fold_change(treated_mean: float, control_mean: float) -> float:
    return treated_mean / control_mean

def classify(fc: float, up: float = 2.0, down: float = 0.5) -> str:
    if fc >= up: return "up"
    if fc <= down: return "down"
    return "flat"
```

`analysis.py`:

```python
from expression_utils import mean, fold_change, classify

tp53 = [320, 305, 315, 980, 1020, 1005]
fc = fold_change(mean(tp53[3:]), mean(tp53[:3]))
print(classify(fc))    # "up"
```

Three import idioms you will use:

```python
import expression_utils                       # then expression_utils.mean(...)
import expression_utils as eu                 # then eu.mean(...)
from expression_utils import mean, classify   # imports those names directly
```

> ⚠️ **Avoid `from module import *`.** It pulls in every public name and makes it impossible to tell where each name came from. Be explicit.

When you `import` a module, Python runs that file top to bottom *once* (the first time it is imported). That is why module-level code is usually only function/class definitions and constants — never expensive work that should not be re-run.

---

## 🧪 Worked example — a tiny pipeline module

Put it all together. Here is a small module file using only constructs from Sessions 01–03; this same module reappears in the Session 12 capstone, now operating on NumPy arrays.

```python
# expression_utils.py
"""Pipeline building blocks for our RNA-seq summary."""

def mean(values: list[float]) -> float:
    """Arithmetic mean. Requires non-empty input."""
    return sum(values) / len(values)

def split_conditions(counts: list[float],
                     n_ctrl: int = 3) -> tuple[list[float], list[float]]:
    """Split a six-count gene row into (control, treated) halves."""
    return counts[:n_ctrl], counts[n_ctrl:]

def gene_summary(symbol: str, counts: list[float]) -> dict:
    """Return a dict of summary stats for one gene's six counts."""
    ctrl, treat = split_conditions(counts)
    ctrl_mean, treat_mean = mean(ctrl), mean(treat)
    fc = treat_mean / ctrl_mean
    return {
        "symbol": symbol,
        "ctrl_mean": ctrl_mean,
        "treat_mean": treat_mean,
        "fold_change": fc,
        "direction": "up" if fc >= 2.0 else "down" if fc <= 0.5 else "flat",
    }
```

Running it on TP53 from Session 01:

```python
gene_summary("TP53", [320, 305, 315, 980, 1020, 1005])
# {'symbol': 'TP53', 'ctrl_mean': 313.33, 'treat_mean': 1001.67,
#  'fold_change': 3.20, 'direction': 'up'}
```

The script from Session 01 has dissolved into three small functions. Each does one thing, each has a name that says what it does, each can be reused on any gene in the dataset.

---

## ⚡ Biotech application

Real differential-expression pipelines look like sequences of these functions: `load_counts` → `filter_low_counts` → `normalize` → `compute_fold_change` → `call_significance` → `annotate` → `report`. A clean implementation is rarely more than a few hundred lines, because every step is a short, named, testable function.

When a reviewer asks *"how did you compute fold-change?"* you should be able to point at one function with one job and read the answer in under thirty seconds. That is the standard to design for.

---

## ⚠️ Common pitfalls

> ⚠️ **Mutable default arguments.** `def f(items=[]):` creates **one** list shared across all calls. Default to `None` and create inside: `def f(items=None): if items is None: items = []`.

> ⚠️ **Forgetting `return`.** A function with no `return` produces `None`. Easy to chain into a `TypeError: NoneType...` two function-calls downstream.

> ⚠️ **Side-effects on arguments.** Mutating a passed-in list or dict surprises the caller. Either document it explicitly or return a new value.

> ⚠️ **Shadowing built-ins.** Do not name variables `list`, `sum`, `mean`, `id`. You will silently overwrite the built-in and produce baffling errors.

> ⚠️ **Functions that print instead of return.** A function whose only output is `print(...)` cannot be composed into a pipeline. Return the value; let the caller decide what to do with it.

---

## ✍ Practice exercises

Use the dataset values from `data/rnaseq_counts.md`. Solutions follow.

1. **(easy)** Write `mean(values)` that returns the arithmetic mean. Test on `[605, 590, 620]` (BCL2 control) — expected ≈ `605.0`.
2. **(easy)** Write `fold_change(treat_mean, ctrl_mean)` returning the ratio, with default `ctrl_mean=1.0`. Show that `fold_change(3.2)` returns `3.2`.
3. **(medium)** Write `classify_gene(counts, n_ctrl=3, up=2.0, down=0.5)` that takes the six-count list and returns `"up"`, `"down"`, or `"flat"`. Test on TP53, BCL2, ACTB (`[2510, 2480, 2530, 2495, 2515, 2470]`).
4. **(medium)** Write `summarize(symbol, counts)` returning a tuple `(symbol, ctrl_mean, treat_mean, fold_change, direction)`. Use multiple-value return. Unpack the result at the call site.
5. **(harder)** Write `summarize_all(experiment)` where `experiment` is a `dict[str, list[float]]` keyed on symbol. Return a list of summary dicts, **sorted descending by fold_change**. Use the functions you wrote above. Apply it to a small dict containing TP53, BCL2, MKI67, ACTB.

---

### 🔓 Solutions

```python
# 1.
def mean(values):
    return sum(values) / len(values)
mean([605, 590, 620])     # 605.0

# 2.
def fold_change(treat_mean, ctrl_mean=1.0):
    return treat_mean / ctrl_mean
fold_change(3.2)          # 3.2

# 3.
def classify_gene(counts, n_ctrl=3, up=2.0, down=0.5):
    ctrl_mean  = mean(counts[:n_ctrl])
    treat_mean = mean(counts[n_ctrl:])
    fc = treat_mean / ctrl_mean
    if fc >= up:   return "up"
    if fc <= down: return "down"
    return "flat"

classify_gene([320, 305, 315, 980, 1020, 1005])     # "up"   (TP53)
classify_gene([605, 590, 620, 220, 240, 210])       # "down" (BCL2)
classify_gene([2510, 2480, 2530, 2495, 2515, 2470]) # "flat" (ACTB)

# 4.
def summarize(symbol, counts):
    ctrl_mean  = mean(counts[:3])
    treat_mean = mean(counts[3:])
    fc = treat_mean / ctrl_mean
    direction  = classify_gene(counts)
    return symbol, ctrl_mean, treat_mean, fc, direction

sym, c, t, fc, d = summarize("TP53", [320, 305, 315, 980, 1020, 1005])

# 5.
def summarize_all(experiment):
    results = []
    for sym, counts in experiment.items():
        sym, c, t, fc, d = summarize(sym, counts)
        results.append({"symbol": sym, "ctrl_mean": c, "treat_mean": t,
                        "fold_change": fc, "direction": d})
    results.sort(key=lambda r: r["fold_change"], reverse=True)
    return results

experiment = {
    "TP53":  [320, 305, 315, 980, 1020, 1005],
    "BCL2":  [605, 590, 620, 220, 240, 210],
    "MKI67": [1850, 1900, 1820, 560, 580, 545],
    "ACTB":  [2510, 2480, 2530, 2495, 2515, 2470],
}
for r in summarize_all(experiment):
    print(r["symbol"], round(r["fold_change"], 2), r["direction"])
# TP53 3.2 up
# ACTB 1.0 flat
# MKI67 0.31 down
# BCL2 0.37 down
```

`lambda r: r["fold_change"]` is an anonymous one-line function — handy for sort keys.

---

## 🔑 Key takeaways

- A function gives a piece of behaviour a name; rebuilding the analysis becomes calling that name.
- Five argument styles cover every call shape you will see: positional, keyword, default, `*args`, `**kwargs`.
- `return` produces a value; `print` only shows one. Pipelines move *values*.
- Local variables stay local. Communicate via arguments and returns, not globals.
- Docstrings and type hints are cheap insurance against future confusion.
- Pure functions are easier to test and compose; push side effects to the edges.
- Organize related functions into modules; import them where needed.

---

## ➡️ Looking ahead

Session 04 bundles related functions *and* their data into **classes** — so an `Experiment` object can carry its count matrix, sample labels, and analysis methods together as one coherent thing.

---

[← Previous: Session 02](session-02-core-data-structures.md) | [Home](../README.md) | [Next → Session 04: Classes & OOP](session-04-classes-and-oop.md)
