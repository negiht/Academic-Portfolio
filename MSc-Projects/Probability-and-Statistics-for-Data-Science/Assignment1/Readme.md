[Course overview](../)

# Sampling and confidence intervals

Compare simulated distributions and estimate uncertainty in survey responses.

[Written assignment](Assignment1.docx) | [Simulation script](Exercise5.R) | [Confidence intervals](Exercise6.R)

Exercise 5 compares empirical quantiles with theoretical values for Poisson and exponential samples. Exercise 6 uses 30 observations to estimate mean grades and the proportion satisfied.

Run from the assignment directory with R installed.

```sh
Rscript Exercise5.R
Rscript Exercise6.R
```

## Simulation design

This exercise uses R to generate samples from:
- Poisson distribution with λ = 3
- Exponential distribution with rate = 1

The script compares samples of size 100 and 10,000, calculates descriptive statistics, creates plots, and compares empirical and theoretical quantiles.

## Exercise 6
This exercise uses R to analyze student grades and satisfaction data.

The script calculates:
- A 95% confidence interval for the mean Marketing score
- A 90% confidence interval for the mean Accounting score
- The percentage of satisfied students
- A 95% confidence interval for the satisfaction proportion
