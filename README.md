# NHS A&E Performance Analysis

*Independent project · Python (pandas, statsmodels) · NHS England open data · April 2024 – November 2026*

## Overview
How well are A&E departments in England coping? This project analyses NHS England's monthly A&E data to measure performance against the **4-hour standard** (95% of patients should be admitted, transferred or discharged within 4 hours of arriving).

I combined and cleaned 24 monthly files (4,758 records), compared Cambridge University Hospitals with England, linked performance to bed pressure, benchmarked trusts and regions, and built a forecast that I then tested against 8 months of newly published data.

📓 **[View the full analysis notebook](NHS_AE_Analysis.ipynb)**

## Key findings
1. **A clear winter dip.** Performance falls every winter (lowest: December 2024, 71.1%; January 2026, 72.5%) and even the best month (March 2026, 77.1%) is far below the 95% standard.
2. **Cambridge University Hospitals (CUH) is catching up.** On major A&E (Type 1), CUH improved from about 51.4% to 57.9% between 2024-25 and 2025-26, compared with England's 59.0% to 60.5%, narrowing the gap from about 7.6 to 2.6 points.
3. **Bed pressure matters over time.** The share of admitted patients waiting 4+ hours for a bed moves closely with performance month by month (r = −0.84).
4. **But differences between hospitals are local.** Across 62 large trusts, bed pressure explains little (r = −0.26). Regions differ by under 6 points, while trusts in the same region differ by up to 48 points.
5. **A simple baseline beat my forecast.** A Holt-Winters model over-predicted 2026-27 performance (average error 1.95 points), while "same month last year" was more accurate (1.08). A year-end jump in March 2026 inflated the trend. Actual performance stalled and fell into winter.

## Method
- **Data:** NHS England, *A&E Attendances and Emergency Admissions*, monthly CSV files (Open Government Licence)
- **Cleaning:** combined 24 files, standardised column names, converted periods to dates, removed empty columns and England TOTAL rows
- **Analysis:** weighted 4-hour performance (patients summed before calculating percentages), Type 1-only comparisons for fairness, Pearson and Spearman correlation
- **Forecasting:** Holt-Winters (additive trend and yearly seasonality), validated against newly published data and a naive baseline using mean absolute error (MAE)

## Data-quality issue found and fixed
When charting 12-hour waits, February 2026 showed **109,298**, about double the surrounding months. I traced it to an England TOTAL row in that one file which my first filter missed. Removing it corrected the figure to **54,649** (4,759 → 4,758 rows). Percentages were unaffected, but counts had been double-counted.

## Limitations
- Only 24 months (2 winters) of training data for forecasting
- Correlation does not show cause and effect
- Trusts may record data differently, and NHS England revises figures
- No data on staffing, bed numbers or patient need

## Tools
Python · pandas · matplotlib · statsmodels · requests · BeautifulSoup · Jupyter

## Author
**Sonia Akter**, MSc Business Intelligence and Analytics · [LinkedIn](https://www.linkedin.com/in/sonia-akter-hr)
