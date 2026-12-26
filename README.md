<div align="center">

# Python Learning Playground

**An organized workspace tracking a practical journey into Python programming, one notebook at a time.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Progress-brightgreen?style=for-the-badge)

</div>

---

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Learning Progress](#learning-progress)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Learning Roadmap](#learning-roadmap)
- [Author](#author)

---

## About

**Python Learning Playground** is a practical, hands-on record of my journey into Python programming. The repository is organized into isolated, topic-specific Jupyter Notebooks, so each concept can be studied, run, and revised on its own.

The long-term goal is to build a strong foundation in core Python and grow it into robust backend engineering skills, with data tooling such as NumPy, Pandas, Matplotlib, and scikit-learn along the way.

> **Approach:** One topic per notebook. Write the code, run it, break it, and understand why.

---

## Tech Stack

| Tool | Purpose |
| ---- | ------- |
| **Python 3** | Core programming language |
| **Jupyter Notebook** | Interactive, cell-by-cell learning |
| **VS Code** | Development environment |
| **Git and GitHub** | Version control and progress tracking |

**Planned libraries:** NumPy, Pandas, Matplotlib, scikit-learn

---

## Learning Progress

<div align="center">

![Progress](https://img.shields.io/badge/Progress-4_of_12_topics_completed-3776AB?style=for-the-badge)
![Completed](https://img.shields.io/badge/Completed-4-2ea44f?style=for-the-badge)
![Up Next](https://img.shields.io/badge/Up_Next-1-f0ad4e?style=for-the-badge)
![Planned](https://img.shields.io/badge/Planned-7-6c757d?style=for-the-badge)

</div>

| # | Topic | Status | What It Covers | Notebook |
|:-:|-------|:------:|----------------|:--------:|
| 01 | Variables and Data Types | ![Completed](https://img.shields.io/badge/Completed-2ea44f?style=flat-square) | Assignment, reassignment, `int`, `float`, `str`, `bool`, `None` | [Open](./1_variables%20and%20datatypes.ipynb) |
| 02 | Operators | ![Completed](https://img.shields.io/badge/Completed-2ea44f?style=flat-square) | Arithmetic, comparison, logical, and assignment operators | [Open](./2_operators.ipynb) |
| 03 | Strings | ![Completed](https://img.shields.io/badge/Completed-2ea44f?style=flat-square) | Indexing, slicing, and string methods | [Open](./3_strings.ipynb) |
| 04 | Conditional Statements | ![Completed](https://img.shields.io/badge/Completed-2ea44f?style=flat-square) | `if`, `elif`, `else`, nested conditions, ternary expressions | [Open](./4_conditionals.ipynb) |
| 05 | Loops | ![Up Next](https://img.shields.io/badge/Up_Next-f0ad4e?style=flat-square) | `for`, `while`, `break`, `continue` | Coming soon |
| 06 | Data Structures | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | Lists, tuples, sets, dictionaries | Coming soon |
| 07 | Functions | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | Parameters, return values, scope, lambda | Coming soon |
| 08 | Modules and Packages | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | Imports, standard library, `pip` | Coming soon |
| 09 | File Handling | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | Reading and writing files | Coming soon |
| 10 | Exception Handling | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | `try`, `except`, `finally`, custom errors | Coming soon |
| 11 | Object-Oriented Programming | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | Classes, objects, inheritance | Coming soon |
| 12 | Data Libraries | ![Planned](https://img.shields.io/badge/Planned-6c757d?style=flat-square) | NumPy, Pandas, Matplotlib | Coming soon |

> `demo.ipynb` is a scratch notebook used for quick experiments.

---

## Getting Started

### Prerequisites

- [Python 3.10+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/) with the Python and Jupyter extensions (recommended)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/loedex/python-learning-playground.git

# 2. Move into the project folder
cd python-learning-playground

# 3. Create a virtual environment
python -m venv .venv

# 4. Activate it
# Linux / macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate

# 5. Install Jupyter
pip install jupyter ipykernel
```

### Running the Notebooks

**In VS Code:** open any `.ipynb` file, click **Select Kernel**, choose the `.venv` environment, then use **Run All**.

**In the browser:**

```bash
jupyter notebook
```

---

## Repository Structure

```text
python-learning-playground/
├── 1_variables and datatypes.ipynb
├── 2_operators.ipynb
├── 3_strings.ipynb
├── 4_conditionals.ipynb
├── demo.ipynb
└── .gitignore
```

> The `.venv` folder is excluded through `.gitignore`.

---

## Learning Roadmap

This repository is updated regularly. Upcoming notebooks follow the Learning Progress table above, moving from core language fundamentals to object-oriented programming and then to data analysis libraries.

---

## Author

**Husnain Ahmad**

[![GitHub](https://img.shields.io/badge/GitHub-loedex-181717?style=for-the-badge&logo=github)](https://github.com/loedex)

---

<div align="center">

If you find this repository helpful, consider giving it a star.

</div>