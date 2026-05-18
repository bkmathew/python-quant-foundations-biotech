[⬅ Prev: Session 12 — Capstone](../sessions/session-12-capstone-biotech-modeling-workflow.md) | [🏠 Home](../README.md) | [Next: Appendix B — Glossary ➡](appendix-b-glossary.md)

---

# Appendix A — Environment Setup

This appendix takes a fresh machine and gets it to a state where every code snippet in the guide will run. It is platform-specific where it has to be (install commands) and platform-neutral everywhere else (everything that happens *after* the install).

If you only read one section, read [§4 The minimum viable environment](#4-the-minimum-viable-environment) — that is enough to run the whole guide.

---

## 📑 Contents

1. [What you need](#1-what-you-need)
2. [Install Python](#2-install-python)
3. [Why a virtual environment](#3-why-a-virtual-environment)
4. [The minimum viable environment](#4-the-minimum-viable-environment)
5. [Run a script](#5-run-a-script)
6. [Run a notebook](#6-run-a-notebook)
7. [Reproducibility — `requirements.txt`](#7-reproducibility--requirementstxt)
8. [Troubleshooting](#8-troubleshooting)
9. [Optional extras](#9-optional-extras)

---

## 1. What you need

> 📘 **Target environment.** Python 3.10 or newer, a terminal, and a code editor. Nothing else is strictly required.

| Component | Minimum | Recommended | Why |
|-----------|---------|-------------|-----|
| Python | 3.10 | 3.11 or 3.12 | Type-hint syntax used in the guide (`list[int]`, `X \| None`) needs 3.10+ |
| Terminal | system default | — | Running `python`, `pip`, and `jupyter` commands |
| Editor | any text editor | VS Code or PyCharm | Syntax highlighting, type checking, integrated terminal |
| Disk space | ~500 MB | ~1 GB | Python + NumPy / Pandas / SciPy / Matplotlib + Jupyter |

You do **not** need Anaconda, a GPU, a cloud account, or a paid IDE. A standard Python install is enough.

---

## 2. Install Python

### macOS

The macOS system Python is too old and should not be used. Install a fresh Python from [python.org/downloads](https://www.python.org/downloads/) (one-click installer) or via Homebrew:

```bash
brew install python@3.12
```

After install, confirm in a new terminal:

```bash
python3 --version    # → Python 3.12.x
which python3        # → /opt/homebrew/bin/python3 (Homebrew) or /usr/local/...
```

### Windows

Download the installer from [python.org/downloads](https://www.python.org/downloads/). During install, **tick "Add python.exe to PATH"** — without this, every `python` and `pip` command in this appendix will say "not recognized".

Then in PowerShell or Command Prompt:

```powershell
python --version     # → Python 3.12.x
```

> ⚠️ **The Microsoft Store Python is a trap.** It works for casual use but isolates files in a way that confuses `pip` and Jupyter on first encounter. Prefer the python.org installer.

### Linux (Ubuntu / Debian)

Most distributions ship with Python 3 already. Confirm the version is ≥ 3.10:

```bash
python3 --version
```

If you need to upgrade:

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
```

The `python3-venv` package is the one that catches people out — without it, the `python -m venv` command below silently fails.

---

## 3. Why a virtual environment

A virtual environment is a self-contained folder with its own copy of Python and its own packages. Two reasons to use one:

- **Isolation.** If you install `numpy==1.26` for this guide and your colleague's project needs `numpy==2.0`, an isolated environment per project means neither breaks the other.
- **Reproducibility.** When the environment is captured in a `requirements.txt` (§7), anyone can recreate it byte-for-byte.

> 📘 **One environment per project.** The rule of thumb is one virtualenv per project folder, named `.venv`, sitting next to the code. Most tools (VS Code, PyCharm) auto-detect a `.venv/` folder.

You can run the guide without a virtual environment — `pip install` into the system Python works — but the moment you start a second project you will regret it. Do it once now.

---

## 4. The minimum viable environment

From the folder where you cloned or downloaded the guide, run these four commands. They are the same on macOS, Linux, and Windows except for the activation step.

```bash
# 1. create the virtual environment in ./.venv
python3 -m venv .venv

# 2. activate it
#    macOS / Linux:
source .venv/bin/activate
#    Windows PowerShell:
.venv\Scripts\Activate.ps1

# 3. upgrade pip itself
python -m pip install --upgrade pip

# 4. install the packages this guide uses
pip install numpy pandas scipy matplotlib jupyter
```

Confirm it worked:

```bash
python -c "import numpy, pandas, scipy, matplotlib; print('OK')"
```

Expected output: a single line, `OK`. Any import error here means a package failed to install — read the pip output, the cause is usually obvious.

> 🔑 **Activation is per-terminal.** Every new terminal you open starts with the system Python; re-run the activate command to switch into the project environment. Your prompt should show `(.venv)` when activated.

### The exact package list

| Package | Used in | Notes |
|---------|---------|-------|
| `numpy` | Sessions 05, 06, 10, 11, 12 | The numerical substrate |
| `pandas` | Sessions 07, 08, 12 | Tables and joins |
| `scipy` | Session 11, 12 | `scipy.stats.ttest_ind` |
| `matplotlib` | Session 09, 12 | Plots |
| `jupyter` | optional | Only if you want notebooks |

No other dependencies are needed.

---

## 5. Run a script

A Python script is a plain `.py` file you run from the terminal. Create one called `hello.py`:

```python
# hello.py
import numpy as np
print("numpy version:", np.__version__)
print("2+2 =", 2 + 2)
```

Run it:

```bash
python hello.py
```

Expected output:

```
numpy version: 1.26.x
2+2 = 4
```

This is how every script in the guide runs. The `Experiment` capstone in Session 12 is one such file, ~120 lines long, that produces `report.png` and `report.csv` when executed.

---

## 6. Run a notebook

Notebooks (`.ipynb` files) are interactive — you run code one cell at a time and see output inline. Recommended for exploring the guide; less recommended for the capstone, where a script is cleaner.

Start the notebook server from your project folder, with the virtualenv activated:

```bash
jupyter notebook
```

A browser tab opens at `http://localhost:8888`. Click **New → Python 3** to create a notebook, then paste any session's code into a cell and press **Shift + Enter** to run it.

> ⚡ **`jupyter lab` is the modernized interface** for the same engine — a slightly nicer UI with tabs and a file browser. Install with `pip install jupyterlab`, launch with `jupyter lab`. Either is fine for this guide.

### A notebook gotcha — the kernel must match the venv

If you install Jupyter globally but create your venv afterwards, the notebook will launch with the global Python and `import numpy` will fail. The fix is to install Jupyter *inside* the venv (which §4 does), or to register the venv as a kernel:

```bash
python -m ipykernel install --user --name=biotech-guide
```

Then in Jupyter, **Kernel → Change Kernel → biotech-guide**.

---

## 7. Reproducibility — `requirements.txt`

To share the exact environment (or restore it on a new machine), freeze the current package list:

```bash
pip freeze > requirements.txt
```

This writes a file that looks like:

```
matplotlib==3.8.4
numpy==1.26.4
pandas==2.2.2
scipy==1.13.0
...plus transitive dependencies
```

On a fresh machine, recreate the environment exactly:

```bash
python -m venv .venv
source .venv/bin/activate         # or the Windows equivalent
pip install -r requirements.txt
```

> 🔑 **Pin versions for any code you publish.** Without pinned versions, a `numpy` minor release six months from now can subtly change behavior. With pinned versions, the same code produces the same numbers next year.

---

## 8. Troubleshooting

The same handful of problems trip up most first-time setups.

### "`python` is not recognized as a command" (Windows)

The Python installer's "Add to PATH" checkbox was not ticked. Re-run the installer, choose "Modify", and tick it; or add `C:\Users\<you>\AppData\Local\Programs\Python\Python312\` (and the `Scripts\` folder inside) to your user PATH manually.

### "`pip` works but `python` opens the Microsoft Store"

Windows aliases `python` to the Store launcher when the real Python isn't first on PATH. Settings → Apps → Advanced app settings → App execution aliases → toggle off both "python.exe" entries.

### `python -m venv .venv` succeeds but `activate` does nothing (Linux)

The `python3-venv` package isn't installed. Run `sudo apt install python3-venv` and re-create the venv.

### `ModuleNotFoundError: No module named 'numpy'` after a successful install

The terminal you're running in is using a different Python than the one `pip install` used. Confirm:

```bash
which python pip          # macOS / Linux
where python pip          # Windows
```

Both should point inside `.venv/`. If they don't, you forgot to activate.

### `matplotlib` plots don't show up

In a script: you need `plt.show()` at the end, or save with `fig.savefig(...)`.
In a notebook: add `%matplotlib inline` at the top of the first cell (Jupyter usually does this automatically).
On a headless server: use `matplotlib.use("Agg")` *before* importing pyplot, and only save figures — no `show()`.

### SSL / certificate errors on `pip install`

A corporate proxy or out-of-date OS certificates. Try `pip install --upgrade certifi` first. If that fails, talk to your IT team rather than blindly adding `--trusted-host` flags — those disable a real security check.

### Jupyter notebook kernel "dies" on import

Almost always means a version mismatch: a NumPy installed for a different Python ABI, usually after a Python upgrade. Recreate the venv from scratch:

```bash
deactivate
rm -rf .venv                      # rmdir /s .venv on Windows
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## 9. Optional extras

None of these are required to complete the guide, but each one earns its weight quickly if you keep working in Python.

| Tool | What it does | When you'd add it |
|------|--------------|-------------------|
| **VS Code** + Python extension | Editor with linting, debugger, Jupyter integration | After ~one week of frustration with a plain text editor |
| **`ruff`** | Very fast linter and formatter (`pip install ruff`) | Once you start writing more than ~200 lines of Python |
| **`mypy`** | Static type checker (`pip install mypy`) | Once you start using type hints (Session 03) seriously |
| **`uv`** | Faster replacement for `pip` and `venv` | If `pip install` is annoyingly slow on your machine |
| **`pytest`** | Test runner | Once you write functions you'd be sad to see silently break |

> ⚠️ **Resist tool-stack inflation early.** A common newcomer trap is spending three days installing tools instead of one day writing code. The five packages in §4 are enough for the entire guide; everything in this table is optional.

---

## 🔑 Key takeaways

- Python 3.10 or newer, installed from python.org or Homebrew (macOS) / apt (Linux). Avoid the Microsoft Store Python.
- One virtual environment per project, named `.venv`, activated per terminal.
- Five packages (`numpy`, `pandas`, `scipy`, `matplotlib`, `jupyter`) cover the entire guide.
- Pin versions with `pip freeze > requirements.txt` for any code you intend to share or revisit.
- Most setup errors are PATH or activation issues, not Python itself — check `which python` first.

---

[⬅ Prev: Session 12 — Capstone](../sessions/session-12-capstone-biotech-modeling-workflow.md) | [🏠 Home](../README.md) | [Next: Appendix B — Glossary ➡](appendix-b-glossary.md)
