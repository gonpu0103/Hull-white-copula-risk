# Hull-White Short-Rate Risk & Copula Dependence Analysis

Quantitative short-rate risk and dependence study refactored from graduate coursework (`WISM410`, Utrecht University), separating modular code (`src/`), narrative execution (`notebooks/`), exported figures (`outputs/figures/`), and the original report annex (`reports/`).

## Executive Summary
- Models interest-rate risk and tail dependence across a portfolio combining a payer swap, a FRA, and a call/option leg under a one-factor Hull-White short-rate framework.
- Focuses on calibration sanity checks, leave-one-out risk attribution, deterministic stress scenarios, and Gaussian vs. Student-$t$ ($\nu = 4$) copula dependence.

## Repository Structure
- `src/`: reusable modules (`curve.py`, `hull_white.py`, `risk_metrics.py`, `copulas.py`).
- `notebooks/01_walkthrough.ipynb`: step-by-step execution and commentary.
- `outputs/figures/`: exported charts linked below.
- `reports/`: original coursework PDF kept as an annex.

## Calibration & Model Assumptions
- Validates theoretical vs. Monte Carlo discount factors $P(0,T)$ and documents the approximation of treating $\theta(t)$ as roughly constant over short horizons (e.g., 10 business days).
- ![Calibration Curve](outputs/figures/calibration_curve.png)

## Risk Attribution & Stress Scenarios
| Metric / View | Key Takeaway | Notes |
| :--- | :--- | :--- |
| $\text{VaR}_{99\%}$ & ES | Payer swap dominates portfolio risk | Check exact numbers from `01_walkthrough.ipynb` |
| Leave-one-out | Removing swap cuts $\text{VaR}_{99\%}$ sharply (~85% in notes) | FRA and call act as partial offsets |
| Deterministic shocks | Concavity/convexity & horizon effects | Bull steepener vs. upward rate shocks |

- ![Leave-One-Out Risk](outputs/figures/leave_one_out_var.png)
- ![Stress Scenarios](outputs/figures/scenarios_pnl.png)

## Dependence & Wrong-Way Risk
- Compares Gaussian and Student$-t$ ($\nu = 4$) copulas, highlighting heavier tail risk under $t$ dependence.
- Discusses wrong-way risk sign interpretation under the portfolio weights ($w_{10y}, w_g$), noting where a $+3\text{ bp}$ move in $\Delta g$ can partially offset rather than worsen exposure.
- ![Copula Tails](outputs/figures/copula_tails.png)

## Known Issues & Reconciliation Notes
- Reconcile the ESG step-up swap schedule implementation against the report specification.
- Fix missing random seeds, unify print formatting, and double-check sign conventions in the wrong-way risk block.
