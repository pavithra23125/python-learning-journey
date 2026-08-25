# 🐍 Python Learning Journey

A structured repository documenting hands-on Python programming, core data structures, algorithms, foundational projects, and data analysis with Pandas — curated as part of the AI Engineering roadmap.

---

## 📌 Repository Structure

```text
├── 0.Projects.ipynb                 # Mini-projects & real-world practical scripts
├── 1.Python-basics.ipynb            # Fundamental programming problems & algorithms
├── 2.Python_lilbraries-Basic.ipynb  # Package management & library basics
├── 3.Python_Data-Structures.ipynb   # Comprehensive guide to Python Data Structures
└── Pandas_DeepDive/                 # Data manipulation & analysis with Pandas
    ├── pandas-fundamentals.ipynb    # Pandas operations, EDA, and Data Cleaning
    ├── hotel_order_details.csv      # Sample order dataset
    ├── hotel_order_details_1200_rows.csv # Extended order dataset
    ├── titanic_sample.csv           # Titanic dataset (CSV format)
    ├── titanic_sample.tsv           # Titanic dataset (TSV format)
    └── titanic_sample.txt           # Titanic dataset (TXT format)
```

---

## 📚 Notebooks Overview

### 1. [0.Projects.ipynb](0.Projects.ipynb)
* **Student Information System**:
  * Interactive CLI application capturing student records, academic details, and CGPA.
  * Multi-subject mark calculation, total/average computation, and dynamic grade classification ($A$ to $E$ and Fail conditions).

---

### 2. [1.Python-basics.ipynb](1.Python-basics.ipynb)
Covers essential programming logic and algorithmic problem solving:
* **Conditional Logic**: Even/Odd checker, largest among three numbers, positive/negative/zero evaluation.
* **Loops & Math**: Multiplication tables, factorial computation, sum of first $N$ natural numbers (formula & loop-based).
* **Number Manipulation**:
  * Number reversal (arithmetic vs. string manipulation)
  * Palindrome verification
  * Prime number checking
  * Armstrong number detection ($3$-digit and general $N$-digit versions)
* **Functions**: Modular calculator & interactive multiple-choice calculator.

---

### 3. [2.Python_lilbraries-Basic.ipynb](2.Python_lilbraries-Basic.ipynb)
* Introduction to `pip` (Python package installer).
* Library importing conventions and aliasing (e.g., `import pandas as pd`).

---

### 4. [3.Python_Data-Structures.ipynb](3.Python_Data-Structures.ipynb)
In-depth walkthrough of built-in Python data structures with syntax, characteristics, and built-in methods:

| Data Structure | Key Concepts & Methods Covered |
| :--- | :--- |
| **Lists** | Indexing, negative indexing, slicing, mutability, `append()`, `extend()`, `insert()`, `remove()`, `pop()`, `clear()`, `index()`, `count()`, `sort()`, `reverse()`, `copy()`, `max()`, `min()`, `sum()`, `sorted()`. |
| **Sets** | Uniqueness, hashing, set modification (`add()`, `update()`, `remove()`). |
| **Tuples** | Immutability, multi-input packing, indexing, slicing, built-in aggregations. |
| **Dictionaries** | Key-value mapping, key overwrite behavior, `keys()`, `values()`, `items()`, `pop()`, `popitem()`, `fromkeys()`, iteration, and dictionary aggregations. |

---

### 5. [Pandas_DeepDive/](Pandas_DeepDive/)
Hands-on exploratory data analysis (EDA) and data manipulation using Pandas:
* **Data Ingestion**: Reading different file formats and delimiters (`read_csv`, `read_table` with CSV, TSV, TXT).
* **Initial Data Inspection**: `shape`, `dtypes`, `head()`, missing value detection with `isnull()`, descriptive statistics with `describe(include='all')`.
* **Business Insights & Aggregations**:
  * Finding unique and distinct items sold (`unique()`, `nunique()`).
  * Grouping and aggregation (`groupby()`).
  * Ranking top-5 best selling items and bottom-10 least sold items.
* **Data Cleaning**: Handling missing values, data type transformations, and dataset preparation.

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.x and Jupyter installed:

```bash
pip install jupyter pandas
```

### Running the Notebooks
Launch Jupyter Notebook or JupyterLab in the root directory:

```bash
jupyter notebook
```

---

## 👤 Author
* **Pavithra B** – [GitHub Profile](https://github.com/pavithra23125)