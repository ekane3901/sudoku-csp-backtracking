# Sudoku CSP Solver: Backtracking, MRV & Arc Consistency

Implementation of a **Constraint Satisfaction Problem (CSP) solver** for 9×9 Sudoku, built in Python as part of a Search & Planning in AI course at the University of Alberta.

The solver combines **Backtracking search** with two variable selection heuristics and **Arc Consistency (AC3)** inference to efficiently solve hard Sudoku puzzles.

---

## Overview

Sudoku is modeled as a CSP where:
- **Variables**: the 81 cells of a 9×9 grid
- **Domains**: each unassigned cell has domain `{1, 2, ..., 9}`
- **Constraints**: no two cells in the same row, column, or 3×3 unit share the same value

The solver uses **Backtracking search** with inference to prune the search space, benchmarked on 95 hard puzzles from the classic `top95.txt` dataset.

---

## Algorithms Implemented

### Backtracking Search
- Recursively assigns values to variables one at a time
- At each step, selects an unassigned variable, tries each value in its domain, and recurses
- Backtracks when a dead end is reached (constraint violation or empty domain)
- Makes a copy of the grid at each recursive call to isolate branches of the search tree

### Variable Selection Heuristics

**First Available (FA)**
- Selects the first unassigned variable found by scanning left-to-right, top-to-bottom
- Simple but can lead to long search paths on hard instances

**Minimum Remaining Values (MRV)**
- Selects the unassigned variable with the smallest domain
- Fails faster by tackling the most constrained variables first
- Significantly reduces solving time on hard puzzles

### Arc Consistency (AC3)
A domain-specific implementation of AC3 for Sudoku:
- When a variable is assigned a value, that value is removed from the domains of all neighbors (same row, column, and 3×3 unit)
- If any neighbor's domain is reduced to size 1, it is added to the processing queue and treated as a new assignment
- If any domain is reduced to empty, the search backtracks immediately

**Pre-processing**: AC3 is run once before search begins, using all initially assigned cells to reduce domains across the grid.

---

## Results

Benchmarked on 95 hard Sudoku puzzles (`top95.txt`):

![Running Time Comparison](running_time_comparison.png)

Each point represents one puzzle. Points **above the diagonal** mean MRV is faster; points **below** mean First Available is faster. MRV dominates on nearly all hard instances — especially the ones that take First Available the longest — demonstrating the practical value of informed variable selection.

---

## Project Structure

```
├── main.py                    # Solver implementation + benchmarking + plotting
├── tutorial_problem.txt       # Single puzzle used for debugging
├── top95.txt                  # 95 hard Sudoku puzzles for benchmarking
├── running_time_comparison.png  # Scatter plot: MRV vs First Available running time
└── requirements.txt
```

---

## Getting Started

**Requirements:** Python 3, NumPy, Matplotlib

```bash
# (Optional) Create a virtual environment
virtualenv -p python3 venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run
python3 main.py
```

Running `main.py` will:
- Load and solve the tutorial puzzle to verify correctness
- Benchmark both heuristics on all 95 puzzles in `top95.txt`
- Generate `running_time_comparison.png`

---

## Key Concepts

- **CSP**: problems defined by variables, domains, and constraints — solved without explicit cost functions
- **Backtracking**: a depth-first search that prunes branches on constraint violations
- **MRV heuristic**: prioritizes the most constrained variable to fail faster and prune more of the search tree
- **AC3**: propagates constraints eagerly, shrinking domains before and during search to reduce branching factor
- **Domain-specific inference**: instead of a general constraint graph, exploits Sudoku's row/column/unit structure directly for efficiency

---

## Technologies

- **Python 3**
- `numpy` — grid operations
- `matplotlib` — scatter plot visualization
