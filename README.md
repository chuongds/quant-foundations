# quant-foundations
Probability simulations and exploratory analysis of market data.
Phase 1: Foundation 

#This phase is for Chuong Thanh Nguyen, who just learnt the basics of Python

Project 1: 
(a)
Birthday Problem: Exact Solution vs Monte Carlo Simulation

The simulation agrees with the exact formula within sampling error: for 58 of 60 values of n, the exact probability lies within ±2 standard errors of the simulated estimate.

Question

In a room of n people, what is the probability that at least two share a birthday?

Assumptions: 365 equally likely birthdays, independent across people, leap days ignored.

Method

Exact. It is easier to count the complement (nobody shares a birthday). Assign birthdays to n labelled people: there are 365^n equally likely ordered assignments, and 365 × 364 × … × (365 − n + 1) of them have all birthdays different. Therefore

P(at least one match) = 1 − [365 × 364 × … × (365 − n + 1)] / 365^n

The formula is valid for whole numbers n ≥ 1. For n > 365 the product contains a zero factor, so the probability is exactly 1 (pigeonhole principle).

Simulation. One trial draws n birthdays independently from 1 to 365 (with replacement, using numpy.random.default_rng(1)) and records whether any value repeats, by comparing the number of unique values with n. The estimate for each n is the fraction of N = 10,000 trials with a repeat. The standard error is √(p̂(1 − p̂)/N), and the error bars show ±2 standard errors.

Results

Exact probability vs simulation

The smallest n with probability above 50% is 23: the exact probability is 0.4757 at n = 22 and 0.5073 at n = 23.
At n = 23 the simulation gives 0.5116, a difference of 0.004 from the exact value, within one standard error (about 0.005).
The exact value lies within ±2 standard errors of the simulated estimate for 58 of 60 values of n (n = 1 to 60), in line with the roughly 95% expected.
At n = 60 the exact probability is 0.9941.
Limitations
Real birthdays are not uniformly distributed, which makes a match slightly more likely than this model predicts. Leap days, twins and seasonal patterns are ignored.
The simulation gives estimates, not exact values. Halving the error requires four times as many trials.
In floating-point arithmetic the formula returns exactly 1.0 from n = 153, although mathematically the probability only reaches 1 at n = 366. At n = 153 the probability of no match is about 4.9 × 10⁻¹⁷, below the resolution of 64-bit floats near 1, so 1 - (tiny number) rounds to 1.0.
How to run

Python 3 with numpy and matplotlib (conda environment quant). Open 01_birthday_problem.ipynb and run all cells. The random seed is fixed at 1, so the results are reproducible.
### Convergence

![Average simulation error vs number of trials](convergence.png)

For n = 23, the average absolute error of the simulation shrinks as N⁻¹ᐟ²: the fitted log-log slope is **−0.455**, against **−0.500** predicted by theory (each point averages 20 repeated runs, so some noise is expected). Cutting the error by a factor of 10 therefore requires 100 times more trials.