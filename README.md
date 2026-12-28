# Hull-White Short-Rate Risk & Copula Dependence Analysis

Quantitative short-rate risk and dependence study refactored from graduate coursework (`WISM410`, Utrecht University), narrative execution (`notebooks/`), exported figures (`outputs/`), and the original report annex (`reports/`).

## Executive Summary
- Models interest-rate risk and tail dependence across a portfolio combining a payer swap, a FRA, and a call/option leg under a one-factor Hull-White short-rate framework.
- Focuses on calibration sanity checks, leave-one-out risk attribution, deterministic stress scenarios, and Gaussian vs. Student-$t$ ($\nu = 4$) copula dependence.

## Repository Structure
- `notebooks/full_code.ipynb`: step-by-step execution and commentary.
- `outputs/`: exported charts linked below.
- `reports/`: original report PDF kept as an annex.

## Calibration & Model Assumptions
- Validates theoretical vs. Monte Carlo discount factors $P(0,T)$ and documents the approximation of treating $\theta(t)$ as roughly constant over short horizons (e.g., 10 business days).
- ![Calibration Curve](outputs/calibration_theta.png)

## Risk Attribution & Stress Scenarios
| Metric / View | Key Takeaway | Notes |
| :--- | :--- | :--- |
| VaR 99% & ES | Payer swap dominates portfolio risk | Check exact numbers from `full_code.ipynb` |
| Leave-one-out | Removing swap cuts VaR 99% sharply | FRA and call act as partial offsets |
| Deterministic shocks | Concavity/convexity & horizon effects | Bull steepener vs. upward rate shocks |



## Dependence & Wrong-Way Risk
- Compares Gaussian and Student-t ($\nu = 4$) copulas, highlighting heavier tail risk under $t$ dependence.
- Discusses wrong-way risk sign interpretation under the portfolio weights ($w_{10y}, w_g$), noting where a $+3\text{ bp}$ move in $\Delta g$ can partially offset rather than worsen exposure.
