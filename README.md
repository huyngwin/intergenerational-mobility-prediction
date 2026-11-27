# Predicting Intergenerational Mobility Across U.S. Counties

What explains why children in some U.S. counties climb the income ladder and children in others don't? This notebook uses **Opportunity Insights** county data (Chetty et al.) to clean the data, explore it and build predictive models.

## Contents (`notebooks/mobility.ipynb`)

- **Part A: Data cleaning.** Snake-case renaming, comma-formatted counts fixed, and suppressed small-sample counties dropped (372 rows).
- **Part B: EDA.** The target's distribution, state and regional variation, correlations and outliers.
- **Part C: Enrichment.** Merging in commuting-zone characteristics.
- **Part D: OLS baseline.** Uses the variables Chetty et al. emphasize (inequality, family structure, income).
- **Part E: Random forest.** Cross-validation and test-set performance.
- **Part F: Interpretation.** Feature importance, 1-D and 2-D partial dependence, and RF-found interactions tested back in OLS.
- **Part H: Economics-only models.** How much economic variables alone explain.
- **Part G: Policy implications.**

The target is *absolute upward mobility*: the expected income rank of a child whose parents sit at the 25th percentile. Models are compared on out-of-sample $R^2 = 1 - \frac{\sum (y_i-\hat y_i)^2}{\sum (y_i-\bar y)^2}$. Adding social-capital features brought $R^2$ up to about 0.78.

## Run it

```bash
pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn
```

Download the county-level data from [Opportunity Insights](https://opportunityinsights.org/data/) and update the paths in section 0.4. The notebook was written in Google Colab.
