# Multi-Horizon Direction Model Report

Generated: 2026-12-02 03:54 UTC

Binary UP/DOWN classification.

**vs baseline** is accuracy minus the always-UP rate. **Bal-acc** is balanced
accuracy, the mean of per-class recall: 0.50 means no discrimination no matter
how high plain accuracy looks. **Calls UP** is the share of predictions that
were UP -- if it approaches 100%, the model has collapsed to the majority class
and its headline accuracy is the base rate rather than skill (flagged ⚠).

Each horizon is a separate problem: its own base rate (up-rates rise with
horizon), its own purged split boundaries, and its own effective sample size.
Row counts are NOT sample sizes -- consecutive 20-day windows share 19 of their
20 days and SPY/QQQ/DIA/IWM are near-copies, so 25,748 rows carry only a few
hundred independent events. Every error bar is sized on the effective count.

**Two kinds of test score.** The candidate table scores models *frozen* at the
end of their training window -- that is how the algorithm and threshold are
chosen. The deployed model is not frozen: **every day it is refit from scratch**
on the labels known by that day's close, scores that one day, and is thrown
away. **As deployed** replays exactly that over the test period -- one model
per day, each day scored against its own outcome -- so it is the out-of-sample
record of what the site serves. Every one of those calls, with the date its
training data ended, is in `reports/<h>/walk_forward.csv`.

## 1D horizon

Independent events (overlapping windows and four correlated ETFs collapsed): **train 5784, val 251, test 479**. Validation spans 252 sessions to hold a comparable number of events at this horizon.

| Model | Thresh | Test acc | vs baseline | Test bal-acc | Calls UP | Test AUC |
|---|---|---|---|---|---|---|
| logistic_regression **(selected)** | 0.520 | 0.5193 | -0.0209 | 0.5216 | 47.3% | 0.5244 |
| random_forest | 0.505 | 0.5120 | -0.0282 | 0.5031 | 61.1% | 0.5027 |
| lightgbm | 0.515 | 0.4755 | -0.0647 | 0.4807 | 43.3% | 0.4866 |
| xgboost | 0.505 | 0.4718 | -0.0684 | 0.4780 | 42.1% | 0.4797 |

Test baseline (majority class): 0.5402 on 1916 rows; actual up-rate 0.5402.

**As deployed** (logistic_regression, test period):

| Fit | Test bal-acc | Test AUC | Calls UP | Independent events |
|---|---|---|---|---|
| Frozen, trained through 2024-01-01 | 0.5216 | 0.5244 | 47.3% | 479 |
| Refit daily (479 separate models) | 0.5061 | 0.5098 | 44.4% | 479 |

Up-rate over these days: 0.540. Days where all four ETF calls were right: 25.5%; all four wrong: 25.7% -- the four move together, so a day is closer to one event than four.

## 5D horizon

Independent events (overlapping windows and four correlated ETFs collapsed): **train 1156, val 49, test 95**. Validation spans 252 sessions to hold a comparable number of events at this horizon.

| Model | Thresh | Test acc | vs baseline | Test bal-acc | Calls UP | Test AUC |
|---|---|---|---|---|---|---|
| logistic_regression **(selected)** | 0.475 | 0.4758 | -0.0784 | 0.4909 | 35.9% | 0.5215 |
| random_forest | 0.535 | 0.4800 | -0.0742 | 0.5111 | 21.4% | 0.5318 |
| lightgbm | 0.520 | 0.5479 | -0.0063 | 0.5270 | 69.6% | 0.5483 |
| xgboost | 0.510 | 0.5347 | -0.0195 | 0.5135 | 69.7% | 0.5396 |

Test baseline (majority class): 0.5542 on 1900 rows; actual up-rate 0.5542.

**As deployed** (logistic_regression, test period):

| Fit | Test bal-acc | Test AUC | Calls UP | Independent events |
|---|---|---|---|---|
| Frozen, trained through 2024-01-01 | 0.4909 | 0.5215 | 35.9% | 95 |
| Refit daily (475 separate models) | 0.4901 | 0.4928 | 54.6% | 95 |

Up-rate over these days: 0.554. Days where all four ETF calls were right: 23.4%; all four wrong: 23.4% -- the four move together, so a day is closer to one event than four.

## 20D horizon

Independent events (overlapping windows and four correlated ETFs collapsed): **train 260, val 39, test 23**. Validation spans 800 sessions to hold a comparable number of events at this horizon.

| Model | Thresh | Test acc | vs baseline | Test bal-acc | Calls UP | Test AUC |
|---|---|---|---|---|---|---|
| logistic_regression | 0.480 | 0.4261 | -0.2005 | 0.5215 | 12.9% | 0.4680 |
| random_forest | 0.490 | 0.4065 | -0.2201 | 0.5200 | 5.7% ⚠ | 0.4921 |
| lightgbm | 0.250 | 0.5174 | -0.1092 | 0.4623 | 70.8% | 0.4379 |
| xgboost **(selected)** | 0.500 | 0.4641 | -0.1625 | 0.4821 | 42.4% | 0.5163 |

Test baseline (majority class): 0.6266 on 1840 rows; actual up-rate 0.6266.

**As deployed** (xgboost, test period):

| Fit | Test bal-acc | Test AUC | Calls UP | Independent events |
|---|---|---|---|---|
| Frozen, trained through 2021-10-25 | 0.4821 | 0.5163 | 42.4% | 23 |
| Refit daily (460 separate models) | 0.4002 | 0.4104 | 60.3% | 23 |

Up-rate over these days: 0.627. Days where all four ETF calls were right: 23.3%; all four wrong: 40.0% -- the four move together, so a day is closer to one event than four.
