<p align="center">
  <img src="https://numpy.org/images/logo.svg" alt="NumPy" width="180">
</p>

<h1 align="center">NumPy Playground</h1>

<p align="center">
  <b>A structured, progressive practice repository for mastering NumPy</b><br>
  The foundational library for numerical computing in Python & Machine Learning
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-success" alt="Level">
  <img src="https://img.shields.io/badge/Step-04%20of%2005-blueviolet" alt="Step">
</p>

---

### 📚 Recommended Learning Path

Follow this exact sequence for the best results:

| Step | Repository | Focus |
|:----:|------------|-------|
| 01 | [Python Essentials](https://github.com/shivamkumar98017/Python-Essential) | Core Python fundamentals |
| 02 | [Python for AI/ML Foundations](https://github.com/shivamkumar98017/py-aiml-foundations) | Intermediate + Advanced Python |
| 03 | [SQL Practice](https://github.com/shivamkumar98017/SQL) | Analytical SQL queries |
| **04** | **[NumPy Playground](https://github.com/shivamkumar98017/numpy-playground)** ← **You are here** | Numerical computing with NumPy |
| 05 | [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice) | Data Analysis & Exploratory Data Analysis |

> Complete Python + SQL first, then master NumPy before moving to Pandas.

> **Note:** Some concepts that are intentionally not covered in this repository are explained in detail in the next repositories of this learning series. Follow the Recommended Learning Path above so you don’t have to re-learn the same topics.

---

## Overview

This repository contains carefully sequenced Jupyter notebooks that take a learner from basic array creation to practical numerical problem-solving.  
The focus is on **conceptual clarity + hands-on fluency**, not just syntax memorization.

Every notebook is designed so that a serious student can demonstrate:
- Systematic learning
- Ability to write vectorized code
- Understanding of how NumPy underpins modern data science and ML pipelines

---

## Learning Objectives

After completing this repository, a learner will be able to:

- Create and manipulate multi-dimensional NumPy arrays efficiently
- Perform advanced indexing, slicing, and boolean selection
- Replace explicit loops with vectorized operations and broadcasting
- Compute statistical aggregations and summary metrics
- Use stacking, random number generation, and seeding correctly
- Solve small end-to-end numerical case studies using pure NumPy

---

## Topics Covered

| Module | Topics |
|--------|--------|
| **Array Fundamentals** | Array creation methods, `shape`, `size`, `ndim`, `dtype` |
| **Access & Modification** | Indexing, slicing, advanced selection |
| **Computation** | Vectorized operations, broadcasting |
| **Statistics** | Aggregations (`sum`, `mean`, `min`, `max`, `std`, etc.) |
| **Advanced Tools** | `hstack`, `vstack`, random module, seeding |
| **Application** | Multiple practice sets + clean case study |

---

## Repository Structure

```text
numpy-playground/
├── 01_ARRAY CREATION_0.1.ipynb
├── 02_ARRAY_CREATION_0_2.ipynb
├── 03_SIZE,SHAPE,NDIM,LEN.ipynb
├── 04_Indexing_&_Slicing.ipynb
├── 05_vectorized_operations_01.ipynb
├── 06_Vectorized_Operation_0_2.ipynb
├── 07_Aggregations_&_Statistic0.1.ipynb
├── 08_Aggregations_&_Statistic0.2.ipynb
├── 09_practice_01.ipynb → 14_PRACTICE__0_5.ipynb   (Practice sets)
├── 15_HSTACK,VSTACK,SEED,RANDOM,CHOICE.ipynb
├── 16_REVISION.ipynb
└── 17_Numpy_Case_Study_Clean.ipynb
```

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/shivamkumar98017/numpy-playground.git
   cd numpy-playground
   ```
2. Open the notebooks **in sequence** using Google Colab or Jupyter Notebook.
3. Execute every cell carefully and experiment by changing values.
4. Attempt the practice notebooks independently before looking at solutions.

---

## Prerequisites

- Basic Python (variables, lists, loops, functions)
- Familiarity with Jupyter / Google Colab environment

> Recommended: Complete **Python Essentials** + **Python for AI/ML Foundations** + **SQL** first.

---

## Tech Stack

- **Python 3**
- **NumPy**
- **Jupyter Notebook / Google Colab**

---

## Why This Repository Matters

This is not a collection of random tutorials. It is a deliberate attempt to build **strong numerical computing fundamentals** — the exact skill that separates average students from those ready for serious Machine Learning coursework.

Teachers and admission committees can clearly see:
- Consistent practice over time
- Structured progression from basics to application
- Willingness to revise and practice repeatedly

---

## Learning Map

```mermaid
flowchart TD
 A["Array Creation"] --> B["Shape, Size & Dimensions"]
 B --> C["Indexing & Slicing"]
 C --> D["Vectorized Operations"]
 D --> E["Aggregations & Statistics"]
 E --> F["Stacking & Random"]
 F --> G["Revision & Case Study"]
```

## What I Practised & Learned

I used NumPy to work through numerical tasks that would become repetitive if I handled each value one by one. The practice datasets included bank transactions, factory production, inventory, temperatures, employee performance, loans, delivery distances, and sales campaigns. I used array operations to filter values, calculate summaries, and apply threshold-based labels.

One idea that became clearer through these exercises was **vectorisation**: instead of writing a loop for every calculation, I can often apply an operation to an entire array. I also practised boolean masks and compound conditions, `np.where()`, row-wise and column-wise calculations with `axis`, and combining or reshaping arrays.

The practical takeaway was learning to inspect an array's shape and dimensions first, then choose the right operation for the task.

## Author

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/318993960?v=4" width="120" height="120" style="border-radius: 50%; border: 3px solid #e1e4e8;" alt="Shivam Kumar"/>
</p>

<p align="center">
  <b>Shivam Kumar</b><br>
  AI/ML Engineer • Cybersecurity Enthusiast<br>
  Motihari, Bihar
</p>

<p align="center">
  <a href="https://github.com/shivamkumar98017">GitHub</a> •
  <a href="https://www.instagram.com/shivamkumar98017/">Instagram</a> •
  <a href="https://www.linkedin.com/in/shivam-kumar-b24677431/">LinkedIn</a> •
  <a href="https://x.com/shivamk344007">X</a> •
  <a href="mailto:shivamk34442@gmail.com">Email</a>
</p>


## Practice Method

To get the most from the notebooks:

1. Run each example and inspect array shape, dimensions, and data type.
2. Predict the output before running indexing, slicing, and broadcasting operations.
3. Rework practice questions using vectorized NumPy operations.
4. Test arrays with different shapes and data types to understand edge cases.
5. Finish with the revision notebook and case study.

### Concepts to Pay Attention To

- Shape compatibility during broadcasting
- The difference between a view and a copy when modifying arrays
- Axis-based aggregation
- Reproducible random results using seeds
- Choosing vectorized operations instead of unnecessary Python loops

### Continue the Data Track

Move on to [Pandas EDA Practice](https://github.com/shivamkumar98017/Pandas-EDA-Practice), then [Feature Engineering](https://github.com/shivamkumar98017/Feature-Engineering).
