[Course overview](../) / Assignment 2

# Sparse PageRank on the Stanford web graph

[View executed notebook](analysis.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Numerical-Optimization-and-Large-Scale-Linear-Algebra/Assignment2/analysis.ipynb) | [Setup](../#running-the-notebooks)

How does damping affect convergence on a graph with 281,903 pages and 2,382,912 links? The notebook stores transitions in compressed sparse row format and redistributes dangling probability uniformly.

| Damping | Power iterations to reach an L1 change below 1e-10 |
| ---: | ---: |
| 0.85 | 118 |
| 0.99 | 1,848 |

At 0.85, Gauss-Seidel took 77 sweeps. The normalized solution differed from the power iteration result by only 1.18e-10 in L1 distance. The methods have different costs per step, so counts alone cannot determine runtime.

## Link experiments

An isolated new page scored 5.33e-7. Adding an incoming link from a second new page raised its score to 9.87e-7. A closed three-page cycle produced 3.56e-6 per new page.

The portfolio version uses the transposed transition matrix for the column-vector solve, computes dangling nodes directly from the graph and preserves the existing transition weights when adding pages.

## Input

Use the course archive `stanweb.dat.zip` containing `stanweb.dat`. Each row supplies a one-based source ID, destination ID and transition probability. The notebook reads the archive directly.
