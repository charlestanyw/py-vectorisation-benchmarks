# distbench

**A notebook exploring how to compute pairwise distance matrices efficiently, and what I learned along the way.**

This repository contains a single Jupyter notebook that documents my exploration of different ways to compute **pairwise Euclidean distance matrices**, with an emphasis on:

- understanding *why* certain approaches are faster or more memory-efficient  
- reasoning about algorithmic and numerical trade-offs  
- recording my learning process, mistakes, and insights  

The goal is not to learn to **think clearly about performance-aware numerical code**.

---

## What’s inside

- One notebook: `distbench.ipynb`

The notebook includes:
- step-by-step reasoning behind each approach  
- multiple implementations (naive, vectorized, blocked, symmetry-aware)  
- correctness checks against SciPy  
- runtime and memory comparisons  
- personal learning notes and reflections  

---

## Why pairwise distances?

Pairwise distance matrices show up in clustering, nearest neighbors, kernel methods, and kernel-based ML methods.

While libraries like SciPy provide optimized solutions, this notebook focuses on:
- *what computation is actually happening*  
- *where memory and time costs come from*  
- *how small changes in formulation affect performance*  

---

## How to view / run

### View on GitHub
GitHub renders the notebook directly — no setup needed.
