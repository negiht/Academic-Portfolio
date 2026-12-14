[MSc projects](../)

# Numerical Optimization and Large-Scale Linear Algebra

Three Python experiments explore how the structure of a matrix changes the way we solve a problem. The first fits ten variables to 625 targets. The second keeps a web graph sparse. The third compresses handwritten digits into low-dimensional subspaces.

| Project | Numerical method | Result |
| --- | --- | --- |
| [01 / Uniform lighting](Assignment1/) | Least squares and constrained optimization | RMSE fell from 0.2417 to 0.1144 after adjusting powers and positions. |
| [02 / PageRank](Assignment2/) | Power iteration and Gauss-Seidel | Raising damping from 0.85 to 0.99 increased the iteration count from 118 to 1,848. |
| [03 / Handwritten digits](Assignment3/) | Truncated singular value decomposition | A shared rank of 18 classified 1,890 of 2,007 examples correctly in the rank sweep. |

Start with [the illumination notebook](Assignment1/analysis.ipynb) for a self-contained experiment. The final heatmaps use the same color scale so differences in uniformity are visible across layouts.

## Running the notebooks

Each guide links to an executed notebook and Google Colab. The saved figures and tables are visible on GitHub. To run locally, open a fresh Python environment in this folder and run

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the selected notebook and run its cells in order. For PageRank and digit recognition, place the course input listed in the project guide beside the notebook, or upload it to the Colab runtime through the Files panel. The course datasets and reading materials are omitted from this public collection.

## About these results

These portfolio editions include fresh runs on the course inputs. The individual guides describe corrections to the original calculations and limitations of each experiment.
