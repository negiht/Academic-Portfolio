[Course overview](../) / Assignment 3

# Handwritten digit classification with SVD

[View executed notebook](analysis.ipynb) | [Open in Colab](https://colab.research.google.com/github/negiht/Academic-Portfolio/blob/main/MSc-Projects/Numerical-Optimization-and-Large-Scale-Linear-Algebra/Assignment3/analysis.ipynb) | [Setup](../#running-the-notebooks)

For each digit, the classifier learns a basis from the leading left singular vectors of its training images. It assigns a new image to the digit whose basis leaves the smallest reconstruction error.

| Experiment | Observed accuracy |
| --- | ---: |
| Shared rank of 18 | 94.17% |
| Separate rank for each digit | 95.07% |
| Two-stage classifier | 95.07% |
| Tangent distance | 93.22% |

The two-stage classifier accepted 35.72% of examples in its first stage at a threshold of 0.150. The notebook also shows misclassified images and compares singular-value decay across classes.

**Evaluation limit.** The rank search used the same 2,007 labeled examples as the accuracy comparison. These exploratory scores may be optimistic. A separate validation split would allow rank selection before final testing.

## Input

Use the course workbook `data.xlsx`. Sheets `azip` and `dzip` contain 1,707 training images and labels. Sheets `testzip` and `dtest` provide the evaluation set. Each column of the image matrices holds one flattened 16 by 16 digit.
