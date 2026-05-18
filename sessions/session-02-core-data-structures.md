[← Previous: Session 01](session-01-python-setup-and-basics.md) | [Home](../README.md) | [Next → Session 03: Functions & Modular Code](session-03-functions-and-modular-code.md)

# Session 02 — Core Data Structures

> ⏱ **Estimated time:** ~90 min · **Prerequisites:** Session 01 · **Target word count:** ~2,700

---

## 📑 Contents

1. [Why this matters for biotech modeling](#-why-this-matters-for-biotech-modeling)
2. [Learning objectives](#-learning-objectives)
3. [The four structures at a glance](#-the-four-structures-at-a-glance)
4. [Lists](#-lists)
5. [Tuples](#-tuples)
6. [Dictionaries](#-dictionaries)
7. [Sets](#-sets)
8. [Nesting & choosing the right structure](#-nesting--choosing-the-right-structure)
9. [Comprehensions](#-comprehensions)
10. [Cost intuition — when each is fast or slow](#-cost-intuition--when-each-is-fast-or-slow)
11. [Biotech application](#-biotech-application)
12. [Common pitfalls](#-common-pitfalls)
13. [Practice exercises](#-practice-exercises)
14. [Solutions](#-solutions)
15. [Key takeaways](#-key-takeaways)
16. [Looking ahead](#-looking-ahead)

---

## ⚡ Why this matters for biotech modeling

In Session 01 we held six TP53 counts in a list and a few scalar variables. That works for one gene. Our dataset has twelve, real experiments have tens of thousands, and each gene also carries metadata — symbol, role, pathway. The model needs **containers** that can hold those numbers and labels together, let you look things up by name, group items into sets, and pass whole bundles around as one value.

Python's four built-in collection types — `list`, `tuple`, `dict`, and `set` — cover almost every shape your data takes before NumPy and Pandas enter the picture in Sessions 05 and 07. Each has a job. Choosing the right one for the access pattern in front of you is the single highest-leverage habit in this whole guide.

---

## 🎯 Learning objectives

1. Distinguish `list`, `tuple`, `dict`, and `set` by ordering, mutability, and access pattern.
2. Index, slice, and iterate over each structure.
3. Use list and dict comprehensions to build collections concisely.
4. Use the most common methods: `append`, `extend`, `update`, `keys`, `items`, `add`, set algebra.
5. Reason qualitatively about lookup cost (constant vs. linear).
6. Nest structures to represent the RNA-seq experiment in pure Python — counts plus metadata, in one bundle.

---

## 🧭 The four structures at a glance

| Type | Ordered? | Mutable? | Allows duplicates? | Indexed by |
|------|----------|----------|---------------------|------------|
| `list` | yes | yes | yes | integer position (`x[0]`) |
| `tuple` | yes | **no** | yes | integer position (`x[0]`) |
| `dict` | yes (insertion order, since 3.7) | yes | keys must be unique | key (`x["TP53"]`) |
| `set` | no | yes | **no** | n/a — membership only (`"x" in s`) |

Read that table whenever you cannot decide which container to reach for. The four columns answer the only questions that matter.

---

## 📋 Lists

A **list** is the workhorse ordered container. You met it in Session 01 holding `[320, 305, 315, 980, 1020, 1005]`.

```python
tp53 = [320, 305, 315, 980, 1020, 1005]
```

### Indexing and slicing

```python
tp53[0]       # 320  — first element
tp53[-1]      # 1005 — last element
tp53[0:3]     # [320, 305, 315]   — control values
tp53[3:]      # [980, 1020, 1005] — from index 3 to end
tp53[::-1]    # [1005, 1020, 980, 315, 305, 320]  — reversed
```

> 📘 **Slice.** A range `start:stop:step`. `stop` is exclusive; any of the three can be omitted. Slicing returns a **new** list — it does not modify the original.

### Mutating methods

| Call | Effect |
|------|--------|
| `lst.append(x)` | add `x` to the end |
| `lst.extend(other)` | append every item of `other` |
| `lst.insert(i, x)` | insert at index `i` |
| `lst.pop()` / `lst.pop(i)` | remove & return last / item `i` |
| `lst.remove(x)` | remove first occurrence of `x` |
| `lst.sort()` | in-place sort |
| `sorted(lst)` | new sorted list (does not mutate) |

```python
gene_symbols = ["ACTB", "GAPDH", "B2M"]
gene_symbols.append("RPL13")
gene_symbols.extend(["TP53", "CDKN1A"])
# gene_symbols == ["ACTB", "GAPDH", "B2M", "RPL13", "TP53", "CDKN1A"]
```

### Iteration

```python
for c in tp53:
    print(c)
```

`len(tp53)` returns `6`. To get both index and value, use `enumerate`:

```python
for i, c in enumerate(tp53):
    print(i, c)
```

---

## 📦 Tuples

A **tuple** is an immutable ordered sequence. Same indexing and slicing as a list; you simply cannot change it after creation.

```python
sample_summary = ("treat_1", "treated", 1, "A")   # id, condition, rep, batch
sample_summary[1]     # "treated"
sample_summary[1] = "control"   # ❌ TypeError — tuples are immutable
```

Two specific superpowers:

**1. Unpacking.** Assign the elements directly to named variables — readable and idiomatic.

```python
ctrl_1, ctrl_2, ctrl_3 = (320, 305, 315)   # parens optional
```

**2. Hashability.** Because tuples cannot change, they can be used as **dictionary keys** or **set elements**. Lists cannot.

```python
expr_by_coord = {("TP53", "treat_1"): 980}   # valid
# {[ "TP53", "treat_1"]: 980}  # ❌ TypeError — list is unhashable
```

> 🔑 **Rule of thumb.** Reach for a tuple when the data is a *fixed-shape record* whose fields won't change — a (gene, sample, value) triple, a configuration constant, a return value with multiple parts.

---

## 🗂 Dictionaries

A **dictionary** maps **keys** to **values**. It is the right container any time you need to look something up *by name* instead of *by position*.

```python
gene_info = {
    "symbol": "TP53",
    "role": "dna_damage",
    "expected": "up",
}
gene_info["symbol"]      # "TP53"
gene_info["pathway"]     # ❌ KeyError
gene_info.get("pathway", "unknown")   # "unknown"
```

### Building and updating

```python
counts_by_gene = {}                     # empty dict (note: {} is dict, not set)
counts_by_gene["TP53"] = [320, 305, 315, 980, 1020, 1005]
counts_by_gene["BCL2"] = [605, 590, 620, 220, 240, 210]

# bulk-update from another dict
counts_by_gene.update({"MYC": [1420, 1395, 1450, 480, 510, 495]})
```

### Iterating

```python
for gene in counts_by_gene:                # iterates over keys
    print(gene)

for gene, counts in counts_by_gene.items(): # iterates over key/value pairs
    print(gene, sum(counts) / len(counts))
```

`.keys()`, `.values()`, and `.items()` return view objects that reflect the current dict state.

### Why dicts dominate biotech code

Lookups are *fast* (constant-time on average — more on that below) and *expressive*. `gene_info["TP53"]` reads like English. When your data has natural labels — gene symbols, sample IDs, pathway names — a dict is almost always the answer.

---

## 🧮 Sets

A **set** is an unordered collection of **unique** items.

```python
housekeeping = {"ACTB", "GAPDH", "B2M", "RPL13"}
de_genes     = {"TP53", "CDKN1A", "BAX", "BCL2", "MKI67", "MYC", "VEGFA"}

"TP53" in housekeeping      # False — fast membership check
housekeeping & de_genes     # set()  — intersection (none in common, as expected)
housekeeping | de_genes     # union of both
de_genes - {"VEGFA"}        # difference: drop VEGFA
```

| Operator / method | Meaning |
|-------------------|---------|
| `a \| b` or `a.union(b)` | union |
| `a & b` or `a.intersection(b)` | intersection |
| `a - b` or `a.difference(b)` | items in `a` but not `b` |
| `a ^ b` | symmetric difference |
| `a.add(x)` | add item (no-op if already present) |
| `a.discard(x)` | remove if present (no error if not) |

> ⚠️ **Empty literals.** `{}` is an empty **dict**, not an empty set. For an empty set, use `set()`.

Sets are the right tool whenever you care about *uniqueness* or *membership*: "which genes appear in both gene panels?", "drop duplicate sample IDs", "is this gene in the housekeeping reference list?".

---

## 🪆 Nesting & choosing the right structure

Real data is rarely flat. The same six TP53 counts can be modelled in several legitimate ways — choose by the access pattern you need next.

**Option A — dict of lists** (good when you mostly look up by gene then iterate over samples):

```python
counts_by_gene = {
    "TP53":  [320, 305, 315, 980, 1020, 1005],
    "BCL2":  [605, 590, 620, 220, 240, 210],
    "MKI67": [1850, 1900, 1820, 560, 580, 545],
}
counts_by_gene["TP53"][3]   # 980 — TP53 in treat_1
```

**Option B — dict of dicts** (good when each gene has metadata *plus* counts):

```python
experiment = {
    "TP53": {"role": "dna_damage", "counts": [320, 305, 315, 980, 1020, 1005]},
    "BCL2": {"role": "anti_apoptotic", "counts": [605, 590, 620, 220, 240, 210]},
}
experiment["TP53"]["role"]       # "dna_damage"
experiment["TP53"]["counts"][3]  # 980
```

**Option C — list of tuples** (good for a fixed-shape "rows" view, like a tiny relational table):

```python
rows = [
    ("TP53", "treat_1", 980),
    ("BCL2", "treat_1", 220),
    ("MKI67", "treat_1", 560),
]
```

A quick decision rule:

| You mostly need to… | Use |
|---------------------|-----|
| iterate in fixed order, modify items | `list` |
| look up by name | `dict` |
| store a fixed-shape record, hash it, or unpack it | `tuple` |
| check membership / deduplicate | `set` |

---

## 🧩 Comprehensions

Comprehensions are compact expressions that *build* a list, dict, or set from another iterable. They replace short `for`-loops that exist only to produce a new container.

### List comprehension

```python
counts = [320, 305, 315, 980, 1020, 1005]

double = [c * 2 for c in counts]                # [640, 610, ...]
big    = [c for c in counts if c > 500]         # [980, 1020, 1005]
labels = ["high" if c > 500 else "low" for c in counts]
```

Read it as: *"a new list whose elements are `c * 2`, for each `c` in `counts`, optionally filtered by a condition."*

### Dict comprehension

```python
counts_by_gene = {
    "TP53":  [320, 305, 315, 980, 1020, 1005],
    "BCL2":  [605, 590, 620, 220, 240, 210],
}
totals = {g: sum(c) for g, c in counts_by_gene.items()}
# {"TP53": 3945, "BCL2": 2485}
```

### Set comprehension

```python
roles = {info["role"] for info in experiment.values()}
# {"dna_damage", "anti_apoptotic"}
```

> 📘 **Comprehension.** A single expression that constructs a new collection by iterating over an existing one, optionally filtering and transforming. Beats a hand-written loop *only* when the body is short — three lines or less.

---

## ⏱ Cost intuition — when each is fast or slow

You do not need formal complexity analysis yet, but a rough mental model helps you pick the right structure when the dataset grows to 20,000 genes.

| Operation | `list` | `dict` | `set` | `tuple` |
|-----------|--------|--------|-------|---------|
| Access by integer index | fast | n/a | n/a | fast |
| Access by key | n/a | **fast** | n/a | n/a |
| `x in container` | slow (scans) | **fast** | **fast** | slow |
| Append / add | fast | fast | fast | immutable — rebuild |
| Memory overhead | low | higher | higher | lowest |

"Fast" here means *constant-time on average* — does not get slower as the container grows. "Slow" means *linear* — gets slower in proportion to size.

The practical consequence: if you find yourself writing `if symbol in big_list:` repeatedly inside a loop, you almost certainly want `big_list` to be a `set` (or a dict's keys) instead.

---

## ⚡ Biotech application

The full Session 12 capstone bundles the entire experiment as a single nested dict that looks roughly like this:

```python
experiment = {
    "ENSG00000141510": {
        "symbol": "TP53",
        "role": "dna_damage",
        "counts": {
            "ctrl_1": 320, "ctrl_2": 305, "ctrl_3": 315,
            "treat_1": 980, "treat_2": 1020, "treat_3": 1005,
        },
    },
    # ... 11 more genes ...
}
```

That structure is enough to ask, *purely with the tools in this session,* "what is TP53's mean in the treated samples?" — no NumPy, no Pandas. Once you can produce that summary by hand with comprehensions, the NumPy / Pandas versions in later sessions become labour-saving devices, not magical black boxes. That is the right relationship to have with them.

---

## ⚠️ Common pitfalls

> ⚠️ **`{}` is an empty dict, not a set.** Use `set()` for an empty set.

> ⚠️ **Lists are unhashable.** They cannot be dict keys or set elements. Use tuples for that.

> ⚠️ **Mutating while iterating.** Modifying a list inside `for x in my_list:` causes confusing skips or `RuntimeError`. Iterate over a copy (`for x in my_list[:]:`) or build a new list.

> ⚠️ **`KeyError` vs `.get()`.** `d[key]` raises if the key is missing; `d.get(key, default)` returns the default. Use whichever expresses your intent — silent fallback is a bug *and* a feature.

> ⚠️ **Confusing `=` (rebind) with mutation.** `a = [1, 2, 3]; b = a; b.append(4)` — now `a` is also `[1, 2, 3, 4]` because both names point at the same list. To copy, use `a.copy()` or `a[:]`.

---

## ✍ Practice exercises

Use the dataset values from `data/rnaseq_counts.md`. Solutions follow.

1. **(easy)** Define `symbols = ["ACTB", "GAPDH", "B2M", "RPL13", "TP53", "CDKN1A", "BAX", "VEGFA", "BCL2", "MKI67", "MYC", "IL6"]`. Print its length and the third item (use indexing).
2. **(easy)** Build a dict `counts_by_gene` containing three entries — `TP53`, `BCL2`, `MKI67` — each mapping to its list of six counts. Then print MKI67's third value (`ctrl_3`).
3. **(medium)** Using a list comprehension over `counts_by_gene.items()` from the previous exercise, produce a list of tuples `(symbol, ctrl_mean)` where `ctrl_mean` is the mean of the first three counts.
4. **(medium-hard)** Treat housekeeping as `{"ACTB", "GAPDH", "B2M", "RPL13"}`. Build a set of "expression-changed" symbols (`{"TP53", "BCL2", "MKI67"}`). Compute their intersection and their union, and test whether `"ACTB"` is in the changed set.
5. **(harder)** Build a nested dict `experiment` keyed on gene **symbol**, with values `{"ctrl": [...], "treat": [...]}` for the three genes above. Using a dict comprehension over `experiment`, produce a new dict `treat_means` mapping each symbol to the mean of its three treated values. Print the symbol with the **highest** treated mean.

---

### 🔓 Solutions

```python
# 1.
symbols = ["ACTB", "GAPDH", "B2M", "RPL13",
           "TP53", "CDKN1A", "BAX", "VEGFA",
           "BCL2", "MKI67", "MYC", "IL6"]
print(len(symbols))     # 12
print(symbols[2])       # "B2M"

# 2.
counts_by_gene = {
    "TP53":  [320, 305, 315, 980, 1020, 1005],
    "BCL2":  [605, 590, 620, 220, 240, 210],
    "MKI67": [1850, 1900, 1820, 560, 580, 545],
}
print(counts_by_gene["MKI67"][2])   # 1820

# 3.
ctrl_means = [(g, sum(c[:3]) / 3) for g, c in counts_by_gene.items()]
# [("TP53", 313.33..), ("BCL2", 605.0), ("MKI67", 1856.66..)]

# 4.
housekeeping = {"ACTB", "GAPDH", "B2M", "RPL13"}
changed      = {"TP53", "BCL2", "MKI67"}
inter = housekeeping & changed     # set()
uni   = housekeeping | changed     # 7 symbols
print("ACTB" in changed)           # False

# 5.
experiment = {
    "TP53":  {"ctrl": [320, 305, 315],  "treat": [980, 1020, 1005]},
    "BCL2":  {"ctrl": [605, 590, 620],  "treat": [220, 240, 210]},
    "MKI67": {"ctrl": [1850, 1900, 1820], "treat": [560, 580, 545]},
}
treat_means = {g: sum(d["treat"]) / 3 for g, d in experiment.items()}
top = max(treat_means, key=treat_means.get)
print(top)   # "TP53"
```

`max(d, key=d.get)` returns the key whose value is largest — a useful idiom worth memorizing.

---

## 🔑 Key takeaways

- Four structures, four jobs: ordered & mutable (`list`), ordered & frozen (`tuple`), keyed lookup (`dict`), unique membership (`set`).
- Lists scale by position; dicts scale by name. The wrong choice does not break code — it makes it slow and unreadable.
- Comprehensions compress build-a-new-collection loops into one expressive line.
- Nesting (dict of lists, dict of dicts, list of tuples) is how you assemble small experiments before reaching for Pandas.
- `tuple` keys + `dict` values give you a poor man's matrix; we will replace this with NumPy and DataFrames in Sessions 05 and 07.

---

## ➡️ Looking ahead

Session 03 wraps these access patterns inside **functions** — so the same "compute mean of treated values" move becomes a named, reusable piece of the model rather than a snippet you keep retyping.

---

[← Previous: Session 01](session-01-python-setup-and-basics.md) | [Home](../README.md) | [Next → Session 03: Functions & Modular Code](session-03-functions-and-modular-code.md)
