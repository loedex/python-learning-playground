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
- [Notebook Overview](#notebook-overview)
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

- [x] Variables and data types
- [x] Operators
- [x] Strings
- [ ] Conditional statements
- [ ] Loops
- [ ] Lists, tuples, sets, and dictionaries
- [ ] Functions
- [ ] Modules and packages
- [ ] File handling
- [ ] Error and exception handling
- [ ] Object-oriented programming
- [ ] NumPy, Pandas, and Matplotlib

---

## Notebook Overview

| # | Notebook | Topics Covered |
|:-:|----------|----------------|
| 1 | [Variables and Datatypes](./1.%20variables%20and%20datatypes.ipynb) | Variable assignment, reassignment, `int`, `float`, `str`, `bool`, `None` |
| 2 | [Operators](./2.%20operators.ipynb) | Arithmetic, comparison, logical, and assignment operators |
| 3 | [Strings](./3.%20strings.ipynb) | String creation, indexing, slicing, and string methods |
| - | [Demo](./demo.ipynb) | Scratch notebook for quick experiments |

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
├── 1. variables and datatypes.ipynb
├── 2. operators.ipynb
├── 3. strings.ipynb
├── demo.ipynb
└── .gitignore
```

> The `.venv` folder is excluded through `.gitignore`.

---

## Learning Roadmap

This repository is updated regularly. Upcoming notebooks follow the Learning Progress checklist above, moving from core language fundamentals to object-oriented programming and then to data analysis libraries.

---

## Author

**HusnainAhmad**

[![GitHub](https://img.shields.io/badge/GitHub-loedex-181717?style=for-the-badge&logo=github)](https://github.com/loedex)

---

<div align="center">

If you find this repository helpful, consider giving it a star.

</div>