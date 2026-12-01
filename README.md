# The Condition Number as a Feature for Optimizer Selection

COM 701 project — Lama Alawlaqi (448540001)

Repository: https://github.com/lsalawlaqi-debug/condition-number-algorithm-selection

This code tests whether the condition number κ(H) helps a machine-learning model choose the cheapest method (Gradient Descent, BFGS, or Newton's method) for strongly convex quadratic problems.

## Files

| File / folder | Content |
|---|---|
| `02_final_benchmark_448540001.ipynb` | The full code: problem generation, the three methods, the benchmark, and the machine-learning stage |
| `requirements.txt` | The Python libraries and their versions |
| `results_02/` | The saved results (CSV files) and the figures |

## Requirements

- Python 3.9 or newer
- The libraries in `requirements.txt`

## Installation

Open a terminal in this folder and run:

```bash
python3 -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How to run

1. Open `02_final_benchmark_448540001.ipynb` in Jupyter, VS Code, or Cursor.
2. Select the `.venv` kernel.
3. Run all cells from top to bottom.

The results are saved in `results_02/`, and the figures in `results_02/figures/`.

**Running the machine-learning stage only:** Section 11 reads the saved CSV files, so it can be run alone (cells 11.1 to 11.5) without running the benchmark again.

## Notebook sections

1. Configuration (seeds and settings)
2. Environment record
3. Problem generation, with a check of the generated matrices
4. Cost model (work counted in matrix–vector products)
5. Optimization methods (GD, BFGS, Newton), with validation tests
6. Theoretical boundary between GD and Newton's method
7. Main benchmark (280 problems, 840 runs), with data checks
8. Labels and reference methods (SBS and VBS)
9. Pre-run features and leakage check
10. Runtime measurement (secondary measure)
11. Machine-learning stage: Model A (without κ) vs Model B (with κ)

## Tests

The notebook includes test cases that run automatically:

- **Section 3.1:** every matrix is symmetric positive definite and has the requested κ.
- **Section 5.1:** the methods are checked on simple problems (for example H = cI, where GD and Newton's method converge in one step), the cost of Newton's method is checked, and a very small budget is checked to give a failure.
- **Section 7.1:** the number of runs, the stopping rule, and the reproducibility of selected runs are checked.

If any test fails, the notebook stops with an error.

## Reproducibility

The seeds are fixed (20261107 for the benchmark and 20261123 for the machine-learning stage), so running the notebook again gives the same results. The versions used in the final run are saved in `results_02/environment.json`.

**Note for macOS (Apple Silicon):** NumPy may show "encountered in matmul" warnings. They are false warnings and do not affect the results, so the notebook hides them.
