# Methods and source note

## Data source and provenance

The input consists of the project-supplied cleaned Labour Force Survey files for 2017-18 and 2018-19, combined in `data/cleaned_formal_lfs.csv`. The supplied project diagnostics show that the formality classification is unavailable in the 2024-25 wave (100% missing); that wave is therefore excluded. The original source bundle did not provide verifiable official release identifiers, publication dates, table numbers, or a full codebook citation. The label “PBS Labour Force Survey” is retained as stated in the supplied project materials, but the official release details have not been independently confirmed. Do not invent missing bibliographic details.

## Analytic population and exclusions

Included records meet all of the following criteria:

1. Survey wave is 2017-18 or 2018-19.
2. `sector_formality` is `Formal`.
3. `gender` is `Male` or `Female`.
4. `monthly_earnings_pkr` is present and greater than zero.

The resulting file has 34,353 records: 17,923 in 2017-18 and 16,430 in 2018-19. The gender counts in the README are the analytic record counts. Other gender categories, if present in source data, are not included in this binary comparison and should not be assumed absent from the source population.

## Descriptive analysis

All reported statistics are unweighted sample statistics. The primary outcome is monthly earnings in nominal PKR. For each wave and subgroup, the code reports sample counts, median and mean earnings by gender, women's share of the subgroup records, and the raw median gap:

`100 × (median male earnings - median female earnings) / median male earnings`

A positive gap means the men's median is higher; a negative gap means the women's median is higher. The denominator is men's median earnings. Medians reduce sensitivity to extreme earnings but do not adjust for occupation, hours, experience, or other factors.

The 2017-18 and 2018-19 comparison is cross-wave description only. No inflation adjustment, panel linkage, hypothesis test, or design-based trend estimate is performed.

## Subgroups and uncertainty

The script reports gaps by broad industry, province, age bracket, and education level. A subgroup is flagged `low_n_flag` when either gender group has fewer than 200 records. For groups meeting the threshold, the script resamples male and female records separately with replacement 1,000 times and reports the 2.5th and 97.5th percentiles of the resulting gap distribution. The random generator seed is fixed at 20261208 for reproducibility.

These are record-bootstrap percentile intervals. They do not account for survey weights, stratification, clustering, or other complex survey design features; they are not official survey confidence intervals. The 200-record threshold is a caution flag, not a formal adequacy guarantee. Estimates can remain unstable even above that threshold.

## Predictive model

An exploratory Ridge regression predicts log monthly earnings for 2018-19 records, using a random 80/20 train/test split (seed 42). Features are gender, province, region, education, age bracket, broad industry, and weekly hours. Missing categories are assigned an `Unknown` level; missing weekly hours are imputed using the training-fold median within the pipeline. Categorical variables are one-hot encoded; weekly hours are median-imputed and standardized. Ridge regularization is alpha=10.

The test set contains 3,286 records; test R-squared is 0.433 and mean absolute error is 0.357 log-PKR. Metrics describe this random same-wave holdout only. The model is not a causal model, does not estimate an adjusted gender wage gap, and should not be described as a forecast. This split may place closely related records from the same survey context in both training and test sets.

## Reproducibility and source caveat

Run `python analysis.py` from this folder. It regenerates the outputs from the included analytic CSV. The analytic CSV is derived from the supplied project-cleaned files, not a raw official microdata download. Confirm official source release details and any course-required citation against the original data documentation before submission. No unverifiable URL, title, year, or table number has been fabricated here.
