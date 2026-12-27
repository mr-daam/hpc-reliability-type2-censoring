# Hardware Reliability Analysis under Type II Censoring

Statistical inference and Monte Carlo simulation study evaluating Mean Time To Failure (MTTF) estimation for High-Performance Computing (HPC) hardware under Type II censoring.

## Project Overview

In reliability engineering, waiting for an entire fleet of hardware components (such as TPUs or servers) to fail is often too costly or time-consuming. **Type II censoring** addresses this by stopping the test once a predetermined number of failures ($r$) is observed out of $n$ units.

This project implements and validates Maximum Likelihood Estimation (MLE) using the **Total Time on Test (TTT)** statistic, audits the severe bias introduced by naive estimators that ignore surviving units, and compares the empirical coverage of **Exact (Pivotal Chi-Square)** vs. **Asymptotic (Wald)** 95% confidence intervals.

## Methodology

* **Data Generation:** Independent lifetimes simulated from an Exponential distribution $T_1, \dots, T_n \sim \text{Exp}(\theta)$, with true MTTF $\theta = 5,000\text{ hours}$ and fleet size $n = 50$.
* **Censoring Scenarios:**
  * **Scenario A ($r = 50$):** Complete data (no censoring).
  * **Scenario B ($r = 40$):** Moderate censoring (20% censored).
  * **Scenario C ($r = 10$):** Severe censoring (80% censored).
* **MLE Estimator:** $\hat{\theta}_{MLE} = \frac{TTT}{r}$, where $TTT = \sum_{i=1}^{r} t_{(i)} + (n - r)t_{(r)}$.
* **Monte Carlo Validation:** $M = 10,000$ iterations per scenario at a 95% confidence level ($\alpha = 0.05$).

## Key Findings

### 1. Bias Audit: MLE vs. Naive Estimator (Scenario C, $r = 10$)
Ignoring surviving units and averaging only observed failure times ($\bar{x}_{naive} = \frac{1}{r}\sum t_{(i)}$) causes severe systematic underestimation of hardware lifespan:

| Estimator | Mean Estimated MTTF (Hours) | Error vs. True Value ($5,000$ hrs) |
| :--- | :---: | :---: |
| **MLE (Correct)** | `4,999.13` | `-0.02%` (Unbiased) |
| **Naive (Biased)** | `585.30` | `-88.29%` (Severe underestimation) |

### 2. Confidence Interval Coverage (Nominal 95%)
Because inference precision depends on the number of observed failures ($r$) rather than total fleet size ($n$), the normal approximation (Wald) degrades under severe censoring due to the right-skewness of the exact $\chi^2_{2r}$ distribution:

| Scenario | Observed Failures ($r$) | Exact CI Coverage ($\chi^2$) | Wald CI Coverage (Normal) |
| :--- | :---: | :---: | :---: |
| **A (No Censoring)** | 50 | `95.23%` | `94.16%` |
| **B (Moderate)** | 40 | `94.89%` | `93.28%` |
| **C (Severe)** | 10 | `95.49%` | `90.79%` |

### 3. Practical Recommendations
* Always incorporate survival times via the TTT statistic to avoid premature hardware replacement and unnecessary operational costs.
* Use **Exact Pivotal Confidence Intervals** whenever the number of observed failures is small ($r < 30$) to maintain nominal coverage.

## Repository Structure

```text
├── reliability_simulation.ipynb   # Python notebook with Monte Carlo simulations, CI coverage audit, and visualizations
├── presentation.pdf               # Full mathematical derivation (Likelihood, Fisher Information, Pivotal Quantity) and results
└── README.md                      # Project documentation
