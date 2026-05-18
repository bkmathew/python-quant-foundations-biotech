[← Previous: Session 03](session-03-functions-and-modular-code.md) | [Home](../README.md) | [Next → Session 05: NumPy Fundamentals](session-05-numpy-fundamentals.md)

# Session 04 — Classes & Object-Oriented Programming

> ⏱ **Estimated time:** ~100 min · **Prerequisites:** Sessions 01–03 · **Target word count:** ~2,800

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [Classes vs. instances](#-classes-vs-instances)
4. [`__init__` and `self`](#-__init__-and-self)
5. [Attributes — instance vs. class](#-attributes--instance-vs-class)
6. [Methods](#-methods)
7. [Dunder methods that earn their keep](#-dunder-methods-that-earn-their-keep)
8. [Composition](#-composition)
9. [Inheritance — a light touch](#-inheritance--a-light-touch)
10. [When OOP helps and when functions are enough](#-when-oop-helps-and-when-functions-are-enough)
11. [Worked example — the `Experiment` class](#-worked-example--the-experiment-class)
12. [Biotech application](#-biotech-application)
13. [Common pitfalls](#-common-pitfalls)
14. [Practice exercises](#-practice-exercises)
15. [Solutions](#-solutions)
16. [Key takeaways](#-key-takeaways)
17. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

By the end of Session 03 we had a small module of free-standing functions — `mean`, `fold_change`, `classify`, `gene_summary` — each taking the count list as input. That works, but every call site has to drag the same supporting data around: the gene symbols, the sample IDs, the index of where "control" ends and "treated" begins. Forget one and the analysis silently uses the wrong split.

A **class** lets you bundle that data and the operations that act on it into one object. Code that previously read `gene_summary(symbol, counts, n_ctrl=3)` becomes `experiment.gene_summary(symbol)` — the experiment *already knows* how to split itself, because it carries the metadata with it. This is the skeleton the rest of the research model hangs on.

---

## 🎯 Learning objectives

1. Distinguish classes from instances and explain what `self` refers to.
2. Define `__init__`, attributes, and methods that operate on instance state.
3. Use the most useful dunder methods (`__repr__`, `__len__`, `__getitem__`).
4. Build object relationships with composition and, lightly, inheritance.
5. Decide when OOP earns its complexity and when free functions are simpler.
6. Wrap our RNA-seq dataset in a working `Experiment` class.

---

## 🧬 Classes vs. instances

A **class** is a *template* — a description of what some kind of object looks like and what it can do. An **instance** is a concrete object built from that template, with its own data.

```python
class Gene:
    pass            # empty class — purely a template

tp53 = Gene()       # an instance
bcl2 = Gene()       # another instance — independent of tp53
```

`tp53` and `bcl2` are both `Gene`-shaped but they are separate things. You can attach data to each independently:

```python
tp53.symbol = "TP53"
bcl2.symbol = "BCL2"
```

> 📘 **Class / Instance.** A *class* defines the type; an *instance* is one specific object of that type. `int` is a class; `42` is an instance. `Gene` is a class; `tp53` is an instance.

Storing data on instances by writing `obj.something = value` works but is brittle (typos go undetected). The proper way to initialize an instance is `__init__`.

---

## 🧱 `__init__` and `self`

`__init__` is the **initializer** — Python runs it automatically when you call the class as a constructor.

```python
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol
        self.counts = counts

tp53 = Gene("TP53", [320, 305, 315, 980, 1020, 1005])
tp53.symbol     # "TP53"
tp53.counts[3]  # 980
```

Two points that confuse beginners and then never confuse them again:

- `self` is the **first parameter of every method** and refers to *this particular instance*. When you call `Gene("TP53", [...])`, Python creates a new empty instance, then calls `__init__(new_instance, "TP53", [...])` behind the scenes. You write `self`; Python supplies the value.
- `__init__` *does not return anything*. It mutates `self` by assigning attributes. Adding `return self` is wrong and confuses readers.

> 📘 **Method.** A function defined inside a class. Methods always take `self` as the first parameter, which is the instance the method is called on.

---

## 🧷 Attributes — instance vs. class

An **instance attribute** belongs to one specific instance:

```python
tp53.symbol = "TP53"        # only tp53 has this
```

A **class attribute** belongs to the class itself and is shared by all instances:

```python
class Gene:
    organism = "human"      # class attribute — shared default

    def __init__(self, symbol):
        self.symbol = symbol

tp53 = Gene("TP53")
bcl2 = Gene("BCL2")
tp53.organism, bcl2.organism      # ("human", "human")
```

Class attributes are great for **constants** that all instances share (`Gene.organism = "human"`). They are a trap when **mutable** — a class-level list or dict is shared across every instance and easy to corrupt by accident. Default to instance attributes; reach for class attributes only when something is genuinely shared and immutable.

---

## 🛠 Methods

A method is a function attached to a class. It receives `self` and can read or update instance attributes.

```python
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol
        self.counts = counts

    def mean(self) -> float:
        """Mean of all six counts."""
        return sum(self.counts) / len(self.counts)

    def fold_change(self, n_ctrl: int = 3) -> float:
        ctrl  = self.counts[:n_ctrl]
        treat = self.counts[n_ctrl:]
        return (sum(treat) / len(treat)) / (sum(ctrl) / len(ctrl))

tp53 = Gene("TP53", [320, 305, 315, 980, 1020, 1005])
tp53.mean()           # 657.5
tp53.fold_change()    # 3.20
```

Methods look almost identical to the free functions from Session 03 — they just *know* which gene they belong to without it being passed in.

---

## ✨ Dunder methods that earn their keep

**Dunder** (double-underscore) methods customize how Python's built-in operations interact with your object. You will not need most of them — but a handful are very high-leverage.

### `__repr__` — a useful printable form

```python
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol
        self.counts = counts

    def __repr__(self):
        return f"Gene(symbol={self.symbol!r}, n={len(self.counts)})"

tp53 = Gene("TP53", [320, 305, 315, 980, 1020, 1005])
tp53     # Gene(symbol='TP53', n=6)   — shown in REPL or by print()
```

The `!r` inside the f-string calls `repr()` on the value (so the string gets quoted). A good `__repr__` tells you *what kind of thing this is and just enough to identify it*. Always worth adding.

### `__len__` — `len(obj)`

```python
class Gene:
    # ...
    def __len__(self):
        return len(self.counts)

len(tp53)    # 6
```

### `__getitem__` — `obj[i]`

```python
class Gene:
    # ...
    def __getitem__(self, i):
        return self.counts[i]

tp53[3]      # 980 — count in treat_1
```

Defining `__len__` and `__getitem__` is enough for Python to let you iterate the object with `for c in tp53:` — a small change that makes the class feel native.

| Dunder | Triggers | Returns |
|--------|----------|---------|
| `__init__(self, ...)` | construction | nothing |
| `__repr__(self)` | `repr(obj)`, REPL display | `str` |
| `__str__(self)` | `str(obj)`, `print(obj)` | `str` |
| `__len__(self)` | `len(obj)` | `int` |
| `__getitem__(self, i)` | `obj[i]` | element |
| `__eq__(self, other)` | `==` | `bool` |

---

## 🧩 Composition

**Composition** means *one object contains another*. Most real research-code structure is composition, not inheritance.

```python
class Sample:
    def __init__(self, sample_id, condition, batch):
        self.sample_id = sample_id
        self.condition = condition
        self.batch = batch

class Experiment:
    def __init__(self, genes, samples):
        self.genes = genes          # list of Gene
        self.samples = samples      # list of Sample
```

The `Experiment` is *not* a kind of `Sample` or a kind of `Gene`. It *has* genes and samples. Composition expresses that relationship directly. If your first instinct in OOP design is "what should subclass what?", flip it: ask "what should *contain* what?" instead.

---

## 🪜 Inheritance — a light touch

**Inheritance** lets one class extend another. The subclass automatically gets the parent's attributes and methods and can override or add its own.

```python
class TimecourseExperiment(Experiment):
    def __init__(self, genes, samples, timepoints):
        super().__init__(genes, samples)       # run parent __init__
        self.timepoints = timepoints           # extra attribute

    def n_timepoints(self):
        return len(self.timepoints)
```

`super().__init__(...)` calls the parent's initializer so you do not have to repeat its work.

Use inheritance only when **every instance of the subclass really *is* a kind of the parent class** — when the parent's methods all make sense for the child. If they do not, you want composition or a separate class instead. Deep inheritance hierarchies are a notorious source of fragile code; in modern Python practice, one level of subclassing is plenty.

---

## ⚖️ When OOP helps and when functions are enough

| Reach for a class when… | Stick with free functions when… |
|-------------------------|----------------------------------|
| The data has several pieces that always travel together. | A single value or list is all the input you need. |
| Multiple functions take the *same* data structure as their first argument. | You have one or two operations and they share no state. |
| You want to enforce an invariant (e.g., "counts and sample IDs must align"). | You just want a transformation: input → output, no state. |
| You will pass this thing around as a single value. | The code is a one-off script. |

> 🔑 **Heuristic.** If you find yourself writing `do_thing(experiment_data, ...)`, `do_other(experiment_data, ...)`, `do_more(experiment_data, ...)` over and over with the *same* `experiment_data`, you have just discovered a class.

OOP is a tool, not a virtue. Plenty of excellent biotech code is plain functions on NumPy arrays and Pandas DataFrames.

---

## 🧪 Worked example — the `Experiment` class

Bringing it together. This class is the central object the Session 12 capstone uses; later sessions will swap its internal `list[list[int]]` for a NumPy array (Session 05) and a Pandas DataFrame (Session 07), keeping the public interface the same.

```python
class Experiment:
    """A small RNA-seq experiment: gene rows × sample columns."""

    def __init__(self, gene_symbols, sample_ids, conditions, counts):
        # invariant checks
        if len(counts) != len(gene_symbols):
            raise ValueError("counts rows must match number of genes")
        if any(len(row) != len(sample_ids) for row in counts):
            raise ValueError("each row must have one count per sample")

        self.gene_symbols = gene_symbols
        self.sample_ids   = sample_ids
        self.conditions   = conditions
        self.counts       = counts

    # ---- dunder hooks ------------------------------------------------
    def __len__(self):
        return len(self.gene_symbols)

    def __repr__(self):
        return (f"Experiment(n_genes={len(self)}, "
                f"n_samples={len(self.sample_ids)})")

    # ---- helpers -----------------------------------------------------
    def gene_row(self, symbol):
        """Return the list of six counts for one gene."""
        i = self.gene_symbols.index(symbol)   # raises ValueError if missing
        return self.counts[i]

    def _mean(self, values):
        return sum(values) / len(values)

    def gene_summary(self, symbol):
        row = self.gene_row(symbol)
        ctrl_idx  = [i for i, c in enumerate(self.conditions) if c == "control"]
        treat_idx = [i for i, c in enumerate(self.conditions) if c == "treated"]
        ctrl_mean  = self._mean([row[i] for i in ctrl_idx])
        treat_mean = self._mean([row[i] for i in treat_idx])
        fc = treat_mean / ctrl_mean
        return {"symbol": symbol,
                "ctrl_mean": ctrl_mean,
                "treat_mean": treat_mean,
                "fold_change": fc}
```

Using it:

```python
exp = Experiment(
    gene_symbols=["TP53", "BCL2", "MKI67"],
    sample_ids=["ctrl_1", "ctrl_2", "ctrl_3", "treat_1", "treat_2", "treat_3"],
    conditions=["control", "control", "control",
                "treated", "treated", "treated"],
    counts=[
        [320, 305, 315, 980, 1020, 1005],
        [605, 590, 620, 220, 240, 210],
        [1850, 1900, 1820, 560, 580, 545],
    ],
)
print(exp)                            # Experiment(n_genes=3, n_samples=6)
exp.gene_summary("TP53")["fold_change"]   # ≈ 3.20
```

The single underscore on `_mean` is a soft signal — *"this is an internal helper; do not rely on it from outside the class"*. Python does not enforce it, but readers respect it.

---

## ⚡ Biotech application

The `Experiment` class is the *boundary* of your research model. Loaders fill it; analysis methods read from it; plotting functions accept it. When the dataset later expands from 12 genes to 20,000 — or from one batch to a multi-batch design — only the class's internals change. Everything upstream and downstream keeps working. That is exactly the property a model needs to evolve safely.

---

## ⚠️ Common pitfalls

> ⚠️ **Forgetting `self`.** A missing `self` parameter in a method definition makes the method effectively a static function — and Python's error messages here are confusing.

> ⚠️ **Mutable class attributes.** `class Gene: counts = []` — every instance now *shares the same list*. Always set mutable defaults inside `__init__`.

> ⚠️ **Doing too much in one class.** A class with twenty methods doing unrelated things is a sign the design needs splitting (composition).

> ⚠️ **Inheritance for code reuse alone.** If `SubClass` overrides most of `BaseClass`'s methods and ignores the rest, you wanted composition, not inheritance.

> ⚠️ **Bypassing `__init__` by setting attributes from outside.** Works, but lets invariants drift. Prefer constructor parameters or dedicated update methods.

---

## ✍ Practice exercises

Use values from `data/rnaseq_counts.md`. Solutions follow.

1. **(easy)** Define a class `Gene` with attributes `symbol` and `counts`, and a method `mean()`. Build an instance for TP53 and print its mean.
2. **(easy)** Add `__repr__` to `Gene` so that `repr(tp53)` returns `Gene(symbol='TP53', n=6)`. Verify with `print(tp53)`.
3. **(medium)** Add a method `Gene.fold_change(n_ctrl=3)` that returns `treat_mean / ctrl_mean`. Compute it for TP53 and BCL2.
4. **(medium-hard)** Define `Experiment` with the four attributes shown above (`gene_symbols`, `sample_ids`, `conditions`, `counts`), `__len__`, and `gene_row(symbol)`. Construct it with TP53 + BCL2 only, and verify `exp.gene_row("BCL2")[0] == 605`.
5. **(harder)** Add `Experiment.summary_table()` that returns a list of dicts — one per gene — each containing `symbol`, `ctrl_mean`, `treat_mean`, `fold_change`, sorted descending by `fold_change`. Reuse `gene_summary` from the worked example.

---

### 🔓 Solutions

```python
# 1.
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol
        self.counts = counts
    def mean(self):
        return sum(self.counts) / len(self.counts)

tp53 = Gene("TP53", [320, 305, 315, 980, 1020, 1005])
print(tp53.mean())     # 657.5

# 2.
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol
        self.counts = counts
    def __repr__(self):
        return f"Gene(symbol={self.symbol!r}, n={len(self.counts)})"

tp53 = Gene("TP53", [320, 305, 315, 980, 1020, 1005])
print(tp53)            # Gene(symbol='TP53', n=6)

# 3.
class Gene:
    def __init__(self, symbol, counts):
        self.symbol = symbol; self.counts = counts
    def fold_change(self, n_ctrl=3):
        ctrl  = self.counts[:n_ctrl]
        treat = self.counts[n_ctrl:]
        return (sum(treat)/len(treat)) / (sum(ctrl)/len(ctrl))

Gene("TP53", [320, 305, 315, 980, 1020, 1005]).fold_change()   # 3.20
Gene("BCL2", [605, 590, 620, 220, 240, 210]).fold_change()     # 0.369

# 4.
class Experiment:
    def __init__(self, gene_symbols, sample_ids, conditions, counts):
        self.gene_symbols = gene_symbols
        self.sample_ids   = sample_ids
        self.conditions   = conditions
        self.counts       = counts
    def __len__(self):
        return len(self.gene_symbols)
    def gene_row(self, symbol):
        return self.counts[self.gene_symbols.index(symbol)]

exp = Experiment(
    ["TP53", "BCL2"],
    ["ctrl_1","ctrl_2","ctrl_3","treat_1","treat_2","treat_3"],
    ["control"]*3 + ["treated"]*3,
    [[320,305,315,980,1020,1005],
     [605,590,620,220,240,210]],
)
assert exp.gene_row("BCL2")[0] == 605

# 5.  (assumes the gene_summary method from the worked example is present)
def summary_table(self):
    rows = [self.gene_summary(s) for s in self.gene_symbols]
    rows.sort(key=lambda r: r["fold_change"], reverse=True)
    return rows
Experiment.summary_table = summary_table   # attach to the class

for r in exp.summary_table():
    print(r["symbol"], round(r["fold_change"], 2))
# TP53 3.2
# BCL2 0.37
```

Assigning a function to a class attribute after the fact (as in exercise 5's `Experiment.summary_table = summary_table`) is a Python trick worth knowing — useful in notebooks where you grow a class incrementally.

---

## 🔑 Key takeaways

- A class is a template; an instance is one concrete object built from it.
- `__init__` initializes an instance; `self` refers to that instance inside every method.
- Instance attributes belong to one object; class attributes belong to the class. Avoid mutable class attributes.
- A handful of dunder methods (`__repr__`, `__len__`, `__getitem__`) make custom objects feel native.
- Composition (objects holding other objects) is usually clearer than inheritance.
- Reach for a class when several functions share the same data structure; otherwise free functions are simpler.
- An `Experiment` object is the natural boundary of a research model — loaders fill it, analyses consume it.

---

## ➡️ Looking ahead

Session 05 introduces **NumPy** — the same kinds of `Experiment` operations, but with the inner `list[list[int]]` replaced by a true 2-D array, where arithmetic on the *whole matrix* becomes a single expression.

---

[← Previous: Session 03](session-03-functions-and-modular-code.md) | [Home](../README.md) | [Next → Session 05: NumPy Fundamentals](session-05-numpy-fundamentals.md)
