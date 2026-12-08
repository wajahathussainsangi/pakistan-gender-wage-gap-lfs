# Short presentation notes

## Talk track

Our question is: how large is the gender wage gap among paid workers classified as formal in the supplied Pakistan Labour Force Survey project data? We restricted the analysis to the 2017-18 and 2018-19 waves because the provided coverage audit shows that formality is completely missing in 2024-25. We kept records with positive monthly earnings and compared male and female medians.

In the 2018-19 analytic sample, there are 14,914 men and 1,516 women. Men's median monthly earnings are PKR 18,000; women's are PKR 13,000. Using the men's median as the denominator, the raw median gap is 27.8%. The corresponding 2017-18 gap is 41.2%, but this difference is descriptive, not a tested trend, and the wages are nominal rather than inflation-adjusted. Women make up 9.2% of the 2018-19 analytic records; that is an unweighted sample share.

The subgroup tables help identify where further investigation may be useful, but small female counts make some comparisons unstable. Our record-bootstrap intervals do not account for the survey design, so we do not present them as official confidence intervals. The Ridge model is only a same-wave random holdout exercise: it predicts log earnings with test R-squared 0.433 and is neither causal nor a future forecast.

Our practical recommendation is for employers to audit pay within comparable roles and grades, then review recruitment, promotion, training, and retention. Better future research needs complete formality information, verified documentation, and survey design variables so that representative estimates and uncertainty can be calculated.

## Likely questions

**Why not use 2024-25?** The supplied coverage audit reports formality missing for every record in that wave. Including it would not answer the formal-sector question.

**Is 27.8% the adjusted gender pay gap?** No. It is the raw difference between unweighted sample medians, divided by the men's median. It does not control for job characteristics or other factors.

**Did the gap truly decline by 13.4 percentage points?** The two sample estimates differ by that amount, but the analysis does not test a trend, account for inflation, or establish that the underlying population gap changed.

**Can these results represent all Pakistani formal workers?** Not as currently analyzed. The estimates are unweighted and the supplied package lacks verified design-based documentation needed to support that claim.

**What does the model prove?** Nothing causal about gender. It is an exploratory prediction benchmark on a random same-wave test split.
