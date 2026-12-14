# GLAB 330.2.1 – Correlation Coefficient and Covariance

## Overview
This project calculates the covariance, variance, standard deviation, and Pearson correlation coefficient between daily temperature (°C) and ice cream sales over a 3-day dataset in Microsoft Excel (`l.chen. GLAB 330.2.1.xlsx`), accompanied by two visualizations confirming the relationship.

## Dataset
| Day | Temperature (X) | Ice Cream Sales (Y) |
| :--- | :---: | :---: |
| Day 1 | 20 | 100 |
| Day 2 | 25 | 120 |
| Day 3 | 15 | 80 |

## Calculation Steps Performed
1. **Means & Sums (`B5:C6`):** Used `=AVERAGE(B2:B4)` (20) and `=AVERAGE(C2:C4)` (100) for baseline averages, and `=SUM(...)` to verify totals (60 and 300).
2. **Deviations from the Mean (`D2:E4`):** Subtracted the locked mean from each day using `=B2-$B$5` (`0, 5, -5`) and `=C2-$C$5` (`0, 20, -20`).
3. **Deviation Products & Covariance (`F2:F4`, `F8`):** Multiplied daily deviations using `=(B2-$B$5)*(C2-$C$5)` (`0, 100, 100`) and averaged them with `=AVERAGE(F2:F4)` to get a population covariance of **66.67** (N = 3).
4. **Squared Deviations & Variance (`G2:H4`, `G9:H9`):** Squared each deviation (`=(D2)^2`, `=E2^2`) and averaged them to find population variance: **16.67** (Temperature) and **266.67** (Ice Cream Sales).
5. **Standard Deviation (`G10:H10`):** Took the square root of each variance (`=G9^(1/2)`, `=H9^(1/2)`), yielding **4.08** (Temperature) and **16.33** (Ice Cream Sales). *(Row 7 also includes `STDEV.S` sample standard deviation checks: 5 and 20.)*
6. **Correlation Coefficient (`F11:H11`):** Divided covariance by the product of both standard deviations (`=F8/(G10*H10)`), resulting in **1.0** (perfect positive linear correlation).

## Visualizations
* **Chart 1 – Correlation between Temperature and Ice Cream Sales:** X Y (Scatter) plot of Temperature (`B2:B4`) vs. Ice Cream Sales (`C2:C4`) with a linear trendline and adjusted axis bounds (X min = 12, Y min = 60).
* **Chart 2 – Temperature And Ice Cream Sales Over Three Days:** Multi-series X Y (Scatter) plot built from helper table `A21:D24` displaying daily Temperature and Ice Cream Sales alongside their horizontal mean lines (X min = 1, Y min = 10).

## Key Takeaway
The positive covariance (**66.67**) and correlation coefficient (**+1.0**) confirm a strong, direct linear relationship: as daily temperature rises, ice cream sales increase proportionally.
