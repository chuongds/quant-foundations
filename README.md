# Quant Foundations

Probability problems solved exactly, then checked by
Monte Carlo simulation in Python.

## 1. Birthday Problem
**Question:** In a group of n people, what is the probability that
at least two share a birthday?

**Theory** (365 equally likely days):
P(n) = 1 - (365/365)(364/365)...((365-n+1)/365)

**Check:** simulated estimates are plotted against the exact
formula with error bars. For n = 23, the exact value is about 0.507.

## 2. Coupon Collector
**Question:** A fair six-sided die is rolled until every face has
appeared at least once. What is the expected number of rolls, E[T]?

**Theory:** T = T_1 + ... + T_6, where T_i is the number of rolls
needed for the i-th new face. T_i is geometric with
p_i = (7-i)/6. By linearity of expectation,
E[T] = 6(1 + 1/2 + ... + 1/6) = 14.7.

**Results:** 10,000 simulations gave a mean of 14.73
(95% CI: 14.61 to 14.85). The error shrinks roughly as 1/sqrt(N).

![Convergence plot](coupon_convergence.png)

**Limitations:** only 20 repeats per N, so the error curve is noisy.

## How to run
Python with numpy and matplotlib. Open a notebook and Run All.