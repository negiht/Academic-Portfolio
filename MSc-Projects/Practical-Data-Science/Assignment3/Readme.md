[Course overview](../) | [Notebook](Human_Decision_Making_Under_Uncertainty.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Practical-Data-Science/Assignment3/Human_Decision_Making_Under_Uncertainty.ipynb)

# Predicting choices under uncertainty

Estimate how often participants select Gamble B in the choices13k dataset.

## Model comparison

| Regressor | Mean absolute error | RMSE | R squared |
| --- | ---: | ---: | ---: |
| Linear regression | 0.1272 | 0.1569 | 0.4994 |
| Decision tree | 0.0985 | 0.1270 | 0.6718 |
| Random forest | 0.0829 | 0.1047 | 0.7770 |

In the saved three-model comparison, the random forest had the lowest mean absolute error. Its predictions differed from the observed choice rate by about 8.3 percentage points on average. The target is an aggregate rate for each problem, so these metrics describe groups of decisions.

## Inputs

Place the [selection rates](c13k_selections.csv) and [gamble definitions](c13k_problems.json) alongside the notebook. Use pandas, NumPy, Matplotlib and scikit-learn.
