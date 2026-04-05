---
name: python-practice
description: >
  Generate a fresh Python practice file for learning data analysis and data
  science concepts across the full Python toolkit — pandas, numpy, scikit-learn,
  statsmodels, matplotlib, scipy, and standard library tools. Use this skill
  whenever the user wants to practice Python for data science, drill a specific
  topic area, or work through coding katas on data analysis concepts. Trigger on
  phrases like "vectorization practice", "pandas practice problems", "numpy
  exercises", "sklearn practice", "statistics problems", "regression exercises",
  "I want to practice [topic]", "make me exercises for [topic]", "create coding
  katas for [topic]", "practice problems on groupby / strings / hypothesis
  testing / clustering / etc.", or any request to practice or drill Python data
  science skills. Even if the user just names a topic area (e.g. "string
  operations", "feature scaling", "Bayesian inference", "linear algebra"),
  treat it as a request for this skill if practice problems are plausible.
---

# Python Data Science Practice Skill

## What this skill produces

A single practice file saved to the user's workspace. The format depends on
the topic (see "Choosing the format" below). The file contains:

- **1 worked example** — a complete solution demonstrating the core concept,
  with a comment explaining the key insight
- **10 practice problems** — ★☆☆☆☆ to ★★★★★, two per difficulty tier
- **1 challenge problem** — noticeably harder; combines concepts or connects to
  a related library/technique
- **A test harness** (for .py files) or **assert cells** (for .ipynb files)
  that verify solutions where auto-checking is feasible

The goal is not just to teach coding, but to reinforce the *concepts and use
cases* a data scientist needs — statistical thinking, when to use which tool,
and why certain approaches work better than others.

Problems should feel fresh even if the same topic has been requested before.
Vary the scenario, variable names, data shapes, and which specific sub-concept
is exercised. Never reuse problems verbatim.

---

## Interpreting the user's request

### Topic selection
- **Topic specified** (e.g. "hypothesis testing", "groupby", "PCA"):
  Center all problems on that topic. The worked example should also be on-topic.
- **No topic specified**: Pick a coherent, practical topic. Default to applied
  data analysis scenarios — housing prices, transit ridership, demographics,
  economic indicators, public health, or other real-world datasets that a
  working analyst would encounter.

### Choosing the format
- **`.py` file** — Use for topics that are primarily about writing functions:
  pandas wrangling, numpy array ops, data cleaning, feature engineering,
  algorithm implementation, vectorization.
- **`.ipynb` notebook** — Use for topics that involve exploration, visualization,
  or statistical reasoning: EDA, distributions, hypothesis testing, regression
  analysis, Bayesian methods, time series decomposition, clustering
  interpretation. Notebooks let you mix markdown explanations with code cells.
- When in doubt, use `.py` — it's simpler and the test harness is more reliable.

### Save location
Save to the user's designated practice folder. Look for a `katas/` directory
in the mounted workspace; if none exists, save to the workspace root. Name the
file `practice_<topic>.py` or `practice_<topic>.ipynb` using a short
snake_case slug (e.g. `practice_groupby.py`, `practice_hypothesis_testing.ipynb`).

---

## Using the reference books

Read `references/book_map.md` (bundled with this skill) to find which book
chapters cover the current topic.

**If the user has the reference books installed** (cloned to a `reference/`
folder in their workspace — see README for setup): read the relevant chapter(s)
using the `Read` tool before writing problems. This grounds your problems in the
book's pedagogy — the notation, the datasets, the way the concept is explained.

**If the reference books are not available**: generate problems from your
training knowledge of the topic. Still cite the relevant chapters in hints
(e.g. "Hint: see ThinkStats, Ch 8") so the user knows where to read more.

Either way:
1. **Create fresh problems inspired by the concepts** — different data,
   different scenarios, never copies of the book's exercises.
2. **Cite chapters in hints** instead of naming methods directly:
   - Instead of: `# Hint: use pd.cut()`
   - Write: `# Hint: review Python for Data Analysis, Ch 7 (Data Cleaning)`
3. If a topic spans multiple books, prefer the book that teaches it most
   practically (see the "Primary book" column in `book_map.md`).

---

## Problem structures by difficulty

Each tier uses a different *structure* — not just harder content, but a
different type of cognitive challenge.

### ★☆☆☆☆ — Fill in the blanks / Fix a broken function
Provide a function that is almost complete but has 1–3 blanks or a small bug.
The student fills in the blanks or fixes the bug.

**Keeping the file runnable:** Never use bare `____` as a placeholder — it
causes a `NameError` and crashes the file. Instead, use `...` (Python Ellipsis)
as the blank. It is syntactically valid anywhere, and the `_check()` harness
detects it and prints `[TODO  ]`. Mark each blank with a `# TODO` comment.

```python
def calculate_density(df):
    """Add a 'density' column = population / area_sq_miles."""
    df["density"] = ...  # TODO: compute density from population and area
    return df
```

For "fix the bug" variants, the function runs but has a logic error (wrong
column, wrong axis, wrong join type) — not a syntax error.

### ★★☆☆☆ — Improve an inefficient or flawed function
Provide a function that *runs* but is inefficient (row-by-row loop) or subtly
wrong (introduces NaNs, drops rows unintentionally, wrong join type). The
student rewrites it correctly and/or efficiently.

```python
def normalize_column_slow(df, col):
    """Rewrite using vectorized pandas operations.
    Hint: review Python for Data Analysis, Ch 7"""
    for i in range(len(df)):
        val = df.loc[i, col]
        df.loc[i, col] = (val - df[col].mean()) / df[col].std()
    return df
```

### ★★★☆☆ — Implement a function from a specification
Provide a clear spec (docstring + expected input/output types) and an empty
function body. The student writes the implementation from scratch.

```python
def monthly_growth_rate(df):
    """Given a DataFrame with ['date', 'revenue'], return the
    month-over-month percentage growth rate as a Series (first value NaN).
    Hint: review Python for Data Analysis, Ch 11 (Time Series)"""
    raise NotImplementedError
```

### ★★★★☆ — Word problem → function
Provide a prose description of a real-world task. No function signature, no
method hints — the student decides the approach, names the function, writes it.

```python
# ╔═══════════════════════════════════════════════════════════════╗
# ║  PROBLEM 8  ★★★★☆                                           ║
# ║  Identify transit deserts                                     ║
# ╚═══════════════════════════════════════════════════════════════╝
#
# You have a DataFrame of census tracts with columns:
#   tract_id, population, num_bus_stops, nearest_rail_miles
#
# A "transit desert" is a tract where population > 5000,
# num_bus_stops < 3, and nearest_rail_miles > 2.0.
#
# Write a function that returns only the transit desert tracts,
# sorted by population descending.
#
# Hint: see ThinkStats, Ch 1 (Exploring Data)

def find_transit_deserts(df):
    raise NotImplementedError
```

### ★★★★★ — Multi-step analysis / conceptual problem
A complex task requiring chaining multiple operations, making statistical
decisions, or combining libraries. The description is open-ended about
implementation — the student thinks about *approach*, not just syntax.

### Challenge (beyond ★★★★★)
Combine 2–3 concepts from the current problem set, or connect to a related
library. A groupby set might end with groupby + per-group regression +
visualization. A statistics set might end with hypothesis testing + confidence
intervals + written interpretation.

---

## Anatomy of each problem

### .py files — header format
```
# ╔═══════════════════════════════════════════════════════════════╗
# ║  PROBLEM N  ★★☆☆☆                                           ║
# ║  Short description of the task.                              ║
# ╚═══════════════════════════════════════════════════════════════╝
```

Function naming: descriptive snake_case. For ★★☆☆☆ "improve this" problems,
suffix the provided function with `_original`; the student writes the corrected
version without a suffix.

### .ipynb notebooks
Each problem is a markdown cell (number, stars, description, hint) followed by
an empty code cell. The worked example has both explanation and solution cells.

---

## Worked example

Demonstrates the core concept at ★★☆☆☆ level with a complete solution and a
comment explaining the key insight. For .py: must be called in `__main__` and
show PASS. For notebooks: should run and print its result.

---

## Test harness (for .py files)

Include this `_check()` helper near the top, right after imports:

```python
def _check(name, fn, expected, *args, **kwargs):
    """Compare fn(*args, **kwargs) against expected result."""
    try:
        actual = fn(*args, **kwargs)
    except NotImplementedError:
        print(f"  [TODO  ] {name}")
        return
    if actual is ...:
        print(f"  [TODO  ] {name}")
        return
    if isinstance(actual, (pd.DataFrame, pd.Series)):
        if any(v is ... for v in actual.values.ravel()):
            print(f"  [TODO  ] {name}")
            return
    try:
        if isinstance(expected, pd.DataFrame):
            pd.testing.assert_frame_equal(actual, expected, check_dtype=False, rtol=1e-5)
        elif isinstance(expected, pd.Series):
            pd.testing.assert_series_equal(actual, expected, check_dtype=False, rtol=1e-5)
        elif isinstance(expected, np.ndarray):
            np.testing.assert_allclose(actual, expected, rtol=1e-5)
        elif isinstance(expected, (int, float)):
            assert abs(float(actual) - float(expected)) < 1e-5, f"{actual} != {expected}"
        else:
            assert actual == expected, f"{actual} != {expected}"
        print(f"  [PASS ✓] {name}")
    except (AssertionError, TypeError) as e:
        print(f"  [FAIL ✗] {name}")
        print(f"    {e}")
```

`check_dtype=False` prevents false failures from dtype mismatches (Categorical
vs object, int32 vs int64). For visual/open-ended problems, use a comment
instead: `# Visual check: run and inspect the plot`.

### .ipynb notebooks
Use `assert` statements after each problem cell. For visual problems, add a
markdown cell: "**Check:** Run the cell above and verify [what to look for]."

---

## Module docstring / notebook header

```python
"""
Python Data Science Practice — <Topic>
========================================
Topic: <topic description>
Libraries: <which libraries are used>
References: <primary book(s) and chapter range>
Difficulty: ★☆☆☆☆ to ★★★★★ + 1 Challenge

Each problem asks you to write, fix, or improve a function.
Run the file to see PASS / FAIL / TODO for each problem.
"""
```

---

## Quality checklist (review before saving)

- [ ] All problems are on-topic — no generic filler
- [ ] Difficulty genuinely ramps (structure changes across tiers, not just length)
- [ ] Problem structures vary: fill-blank → fix → implement → word problem → multi-step
- [ ] Hints cite book chapters, not method names
- [ ] For .py: `check_dtype=False` is in `_check()`
- [ ] For .py: worked example is called in `__main__` and shows PASS when run
- [ ] For .ipynb: worked example cell runs and prints output
- [ ] Fill-in-the-blank problems use `...` (Ellipsis), never bare `____`
- [ ] File runs end-to-end without crashing (stubs and blanks print `[TODO  ]`)
- [ ] No solutions accidentally included
- [ ] Saved to the user's practice folder with a descriptive filename
- [ ] Provided the user a link to the file
