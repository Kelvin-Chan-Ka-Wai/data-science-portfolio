---
title: CHAN KA WAI - Data Science Portfolio
---

# CHAN KA WAI

**Data science student, University of Macau — CISC7204 Data Science and Data Visualization.**

I turn messy tabular data into figures that answer one specific question. My work is built on
Python (pandas, NumPy), the Bokeh visualisation stack (both the `plotting` and the `models`
interfaces, `gridplot`, `HoverTool`, colour mappers), ipywidgets for interactive filters, and
Jupyter for reproducible notebooks. I care about the unglamorous parts too: readable axis
labels, stated units, honest limitations, and a README that lets someone else run the analysis.

[GitHub profile](https://github.com/Kelvin-Chan-Ka-Wai) ·
[Project repository](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project) ·
[Semester project](#semester-project-hotel-booking-cancellation)

## Semester Project: Hotel Booking Cancellation

**Research question.** Can booking and guest characteristics rank cancellation risk, and how
well does a model trained on one hotel booking dataset transfer to another?

**Method and findings.** Team 04 compared logistic regression, a decision tree and a random
forest. Grouped splits kept bookings with the same predictor values together. The forest's
threshold (0.47) was selected using development predictions. On the untouched 7,254-booking
holdout, it achieved **F1 0.792** and **ROC-AUC 0.929**. In the separate nine-feature transfer
test, ROC-AUC dropped from **0.795 internally to 0.676 externally**.

**What a flag meant.** At 0.47 the forest flagged 2,577 of 7,254 holdout bookings. Of the
flagged bookings, **1,961 canceled (76.1% precision)** and 616 did not. The model missed another
415 cancellations. The threshold maximized development F1; an operating threshold would also
need intervention costs and staff capacity.

![Grouped holdout model comparison for hotel booking cancellations](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/02_holdout_model_comparison.png)

**Figure 1. Main holdout.** The full-feature forest's headline result is the `Forest`,
`OOF_tuned` row at threshold `0.47` in the
[main holdout metrics](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/main_metrics_python_check.csv).

![Nine-feature internal versus external model performance on hotel bookings](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/06_internal_vs_external.png)

**Figure 2. Transfer test.** The same nine-feature forest and threshold `0.43` were applied to
7,255 internal holdout bookings and 119,390 external bookings. Compare the two rows in the
[transfer-test metrics](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/external_metrics_python_check.csv).
This is a different fit and holdout from Figure 1.

**My contribution.** I was the team scribe and reporter: I recorded meeting decisions and
actions, edited the video, and was assigned to deliver the seven-minute presentation. My
final story follows one fixed run from the archived predictions and workbook to the metrics
and figures, without mixing them with an earlier deck.

**Limitation.** The external datasets do not use identical definitions or capture all fields
at the same decision point. The transfer result is a stress test, not a deployment guarantee
or evidence about what causes cancellations.

**Status:** analysis and presentation materials completed. See the
[Team 04 project archive](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037)
for the two dataset sources, locked requirements, reproduction instructions and saved results.
These are team results; this portfolio does not republish the raw bookings.

## Technical skills

| Area | Tools I have used on real data |
|---|---|
| Data wrangling | pandas (grouping, aggregation, joins, time series, missing values), NumPy |
| Visualisation | Bokeh 3.x (`plotting` + `models`, `gridplot`, `LinearColorMapper`, `HoverTool`, `Tabs`, `Span`, `LabelSet`), matplotlib |
| Interactivity | ipywidgets (`interact`, `IntSlider`), Bokeh widgets and toolbars |
| Statistics | descriptive statistics, distributions, hypothesis testing, confidence intervals, correlation |
| Modelling | scikit-learn basics (regression, classification, cross-validation) |
| Reproducibility | Jupyter, pinned `requirements.txt`, Git/GitHub, GitHub Pages, CI that re-runs the notebooks |

## Project showcase

### Visual analytics of population density, car prices and Olympic performance

**Research question.** Can three very different public datasets — World Bank population density,
the 1985 UCI automobile market, and the Rio 2016 Olympic athletes — be turned into readable
interactive Bokeh visualisations, and what do they actually tell us about convergence, price
skew, and medal efficiency?

**Findings.** Three results, each carried by one figure: German and Swiss population density
converged between 1961 and 2015 (the gap falls from 72.7 to 23.9 people per square kilometre);
mean car price differs by a factor of 5.8 across manufacturers and the distribution is skewed,
so the median provides a useful reference; and Olympic athlete medal credits track the size
of the delegation (r = 0.87), although the credits are not official medal-event totals.

**Status: completed** (course project, October 2026). **Repository:**
[data-science-project](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project) — three
notebooks, the datasets, the figure script and a full README.

#### Visualisation 1 — population density converged

![Population density of Germany and Switzerland, 1961-2015, converging from a gap of 72.7 to 23.9 people per square kilometre](assets/population_density_germany_switzerland.png)

Germany's population density rose from **210.2 to 233.6 people/km²** (+11.1%) and Switzerland's
from **137.5 to 209.7** (+52.5%) between 1961 and 2015. The gap between them narrowed from
**72.7 to 23.9 people/km² — a 67% reduction**. Switzerland grew faster from a lower base; the two
countries are converging, not diverging.

#### Visualisation 2 — car prices are skewed, not merely spread out

![Mean car price by manufacturer in the 1985 US market, ranging from 6,007 USD for Chevrolet to 34,600 USD for Jaguar, with the 10,295 USD median marked](assets/car_mean_price_by_make.png)

Mean price per manufacturer spans **6,007 USD (Chevrolet) to 34,600 USD (Jaguar) — a factor of
5.8x** — while the **median car costs only 10,295 USD** and just 14 of the 201 cars cost more than
30,000 USD. The mean is dragged upward by a handful of luxury brands, which is exactly why the
median is the more honest summary of "a typical car" here.

#### Visualisation 3 — medals track delegation size

![Scatter of total medals against athletes sent at Rio 2016 for 207 countries, with a Pearson correlation of 0.87 and Jamaica, Serbia and the USA labelled](assets/olympics_medals_vs_athletes.png)

Medal totals correlate strongly with delegation size at Rio 2016 (**Pearson r = 0.87, n = 207
countries**): the USA sent 567 athletes and recorded 264 athlete medal credits. Among countries
with at least 20 athletes, **Jamaica** (57 athletes, 30 credits, 0.53 per athlete) and **Serbia**
(103, 53, 0.51) had higher credits per athlete than the USA (0.47).

#### Limitation

**These are descriptive associations from aggregated public data, not causal claims.** The
Olympic dataset counts *athletes*, not medal events, so a single team medal is multiplied across a
whole squad; the population figures are country-level World Bank aggregates that hide internal
regional variation; and the car prices are a 1985 snapshot in unadjusted USD. The "efficiency"
ranking in particular should not be read as a performance measure — it is a ratio computed on a
small sample, and it rewards countries that concentrate athletes in a few successful events.

## Reproducing this work

```bash
git clone https://github.com/Kelvin-Chan-Ka-Wai/data-science-project.git
cd data-science-project
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/          # or, headless:
jupyter nbconvert --to notebook --execute --inplace notebooks/01_population_density.ipynb
python scripts/make_figures.py --html-only  # regenerate the three Bokeh figures as interactive HTML
```

The visual analytics inputs are committed under `data/`, including country-level Olympic totals,
so no download step is needed. Versions are pinned;
the repository also has a GitHub Actions workflow that re-runs all three notebooks on every push.

## What I am working on next

- **Depth, not just description:** add a regression with confidence intervals to the Olympic
  analysis, so the r = 0.87 claim comes with an uncertainty range instead of a bare number.
- **Linked views:** brushing the population chart to filter the Olympic dashboard.
- **Written case studies:** a short plain-language narrative per figure for a non-technical reader.

---

*Built with Jupyter, Bokeh and GitHub Pages. See the
[dataset and sharing notes](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project/blob/main/data/README.md)
for the visual analytics inputs and the scope of the current privacy change.*
