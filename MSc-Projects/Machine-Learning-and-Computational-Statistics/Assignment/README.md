[Course overview](../) | [Notebook](Assignment.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Machine-Learning-and-Computational-Statistics/Assignment/Assignment.ipynb)

# Hyperspectral analysis of Salinas

Estimate material proportions in mixed pixels and classify land cover from spectral measurements.

[PDF report](Assignment.pdf) | [Spectral cube](Salinas_cube.mat) | [Endmembers](Salinas_endmembers.mat) | [Ground truth](Salinas_ground_truth.mat) | [Classification labels](classification_labels.mat)

## Selected test results

| Model | Recorded accuracy |
| --- | ---: |
| 3-nearest neighbors | 98.66% |
| Linear discriminant analysis with shrinkage | 98.52% |

These scores come from the saved test cells. The difference is 0.14 percentage points on this split. Reconstruction error answers a separate question about how closely a mixture reproduces a measured spectrum.

## Notebook setup

Keep all four MAT files beside the notebook. Use NumPy, SciPy, Matplotlib, seaborn, scikit-learn and PySptools with CVXOPT for fully constrained least squares. Upload the MAT files separately when using Colab.

## Spectral unmixing

The first part of the assignment focused on estimating abundance maps from hyperspectral data.

The following methods were compared:
- Least Squares
- Least Squares with sum-to-one constraint
- Non-negative Least Squares
- Fully Constrained Least Squares
- LASSO

The methods were evaluated using reconstruction error and visual comparison of abundance maps.

## Part 2: Classification
The second part focused on classifying hyperspectral pixels into classes.

The classification methods included:
- Naive Bayes
- Minimum Euclidean Distance
- k-Nearest Neighbors
- Bayesian Classifier / Linear Discriminant Analysis

The classifiers were evaluated using:
- 10-fold cross-validation
- Test set accuracy
- Normalized confusion matrices

## Part 3: Combination
The final part compared the results from spectral unmixing and classification.

Spectral unmixing provides fractional information about material composition, while classification assigns a single class label to each pixel. The assignment compared how both approaches can be useful for interpreting hyperspectral images.
