[Course overview](../) / Assignment 1

# Uniform lighting under a power budget

[View executed notebook](analysis.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Numerical-Optimization-and-Large-Scale-Linear-Algebra/Assignment1/analysis.ipynb) | [Setup](../#running-the-notebooks)

How evenly can ten lamps illuminate a 25 by 25 floor grid? Each column of the design matrix describes how one lamp contributes to every floor sample under an inverse-square model.

| Configuration | RMSE |
| --- | ---: |
| Equal power | 0.2417 |
| Unconstrained least squares, fixed positions | 0.1404 |
| Nonnegative powers summing to ten, fixed positions | 0.1558 |
| Same budget, best of 1,000 sampled layouts | **0.1144** |

The budget makes the original layout harder to fit. Allowing the positions to change yielded a better feasible solution. Each layout is normalized separately, so the comparison measures uniformity and cannot establish energy savings.

## Reproducing the search

All coordinates are included. NumPy solves the unconstrained fit and SciPy's SLSQP solver allocates power. The layout search uses seed 42 and retains the best feasible candidate across all trials.

The portfolio version keeps both residual vectors one-dimensional and computes the mean squared error over all 625 samples before taking the square root. This fixes a broadcasting error in the original constrained calculation.
