# Pakistan Formal-Sector Gender Wage Gap

## Overview

This project analyzes gender differences in monthly earnings among paid workers classified as formal in the supplied cleaned Pakistan Labour Force Survey (LFS) files for the 2017–18 and 2018–19 survey waves. It covers Part 3 deliverables including descriptive subgroup gap tables, an exploratory Ridge regression holdout benchmark on 2018–19 log monthly earnings, a stakeholder-set illustrative target, poster generation scripts/notebooks, and supporting documentation.

**Note on 2024–25 data:** The supplied coverage audit indicates that formality classification is 100% missing in the 2024–25 wave, so 2024–25 records are excluded rather than treated as formal.

## Team & Group Details

* **Group Code:** 101448-3
* **Wajahat Hussain Sangi (Team Lead):** ERP 37283
* **Abdullah Asim (Spokesperson):** ERP 37334
* **Bharat:** ERP 37303
* **Zainab Rehan:** ERP 37241

## Main Findings

| Survey wave | Men (n) | Women (n) | Men median monthly earnings | Women median monthly earnings | Raw median gap |
| --- | --- | --- | --- | --- | --- |
| 2017–18 | 16,029 | 1,894 | PKR 17,000 | PKR 10,000 | 41.2% |
| 2018–19 | 14,914 | 1,516 | PKR 18,000 | PKR 13,000 | 27.8% |

* **Gap formula:** `(median male earnings - median female earnings) / median male earnings` (reported in percentage terms), where positive values indicate higher men's median earnings and negative values indicate higher women's median earnings.


* **Descriptive scope:** All figures are unweighted sample statistics in nominal PKR. The 13.4 percentage-point difference between 2017–18 and 2018–19 is descriptive only and does not represent an inflation-adjusted or statistically tested trend.


* **Sample share:** Women account for 9.2% of the 16,430 formal paid-worker records in the 2018–19 analytic sample (an unweighted record share, not a population estimate).


* **Illustrative planning target:** A 22.2% illustrative target reflects a 20% relative reduction from the 2018–19 raw median gap of 27.8% and is a stakeholder-set planning illustration rather than a forecast or causal effect.



## How to Run

Place the cleaned formal dataset at `data/cleaned_formal_lfs.csv` (34,353 formal paid-worker records with positive monthly earnings across 2017–18 and 2018–19) and run the notebooks or Python scripts from the project root:

* **Notebooks:** Execute `part3_prescriptive_and_model.ipynb` first to generate the CSV outputs in `outputs/`, followed by `part3_poster_and_exports.ipynb` to render `outputs/poster.png` and `outputs/poster.pdf`.


* **Scripts:** Alternatively, run `python analysis.py` and `python poster_original_style.py` using `pandas`, `numpy`, `matplotlib`, and `scikit-learn`.



## Repository Contents

* `part3_prescriptive_and_model.ipynb` — Formal-data validation, subgroup gap and record-bootstrap calculations, 2018–19 Ridge regression holdout evaluation, and illustrative target math.


* `part3_poster_and_exports.ipynb` — Poster generation notebook producing `outputs/poster.png` and `outputs/poster.pdf`.


* `analysis.py` and `poster_original_style.py` — Script equivalents for generating tables, model metrics, and poster outputs.


* `data/cleaned_formal_lfs.csv` — Analytic dataset restricted to formal paid workers with positive monthly earnings in 2017–18 and 2018–19.


* `outputs/overall_gaps.csv`, `sector_gaps.csv`, `province_gaps.csv`, `age_gaps.csv`, `education_gaps.csv`, `model_metrics.csv`, `poster.png`, `poster.pdf` — Generated analytical tables, holdout model metrics, and poster files.


* `ACTIONS.md` — Employer measurement recommendations, action plan, and illustrative target notes.


* `METHODS_AND_SOURCES.md` — Inclusion rules, descriptive and bootstrap definitions, Ridge model specifications, and data provenance caveats.


* `PRESENTATION_NOTES.md` — Presentation talk track and responses to common questions.


* `GENAI_DISCLOSURE.md` — Disclosure of generative AI assistance and author verification responsibilities.



## Limitations & Disclosures

* **Unweighted sample & bootstrap intervals:** Estimates are unweighted and do not incorporate survey weights, strata, or clusters, and record-bootstrap percentile intervals (1,000 resamples, seed `20261208`) are not official survey-design confidence intervals. Subgroups with fewer than 200 men or 200 women are flagged `low_n_flag` without bootstrap intervals.


* **Model scope:** The Ridge regression (`alpha=10.0`) on 2018–19 log monthly earnings uses a random 80/20 split (`random_state=42`, `test_n=3,286`, test $R^2 = 0.433$, $\text{MAE} = 0.357$ log-PKR) with features for gender, province, region, education level, age bracket, broad industry, and weekly hours. It is a same-wave predictive exercise, not a causal estimate, wage-gap adjustment, or forecast.


* **Data provenance & GenAI use:** The supplied bundle does not include independently verified official release identifiers or full codebook citations, and generative AI tools assisted with code drafting, interpretation, layout, and documentation editing under project-team review.
