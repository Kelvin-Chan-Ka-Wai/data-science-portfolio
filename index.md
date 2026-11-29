---
title: CHAN KA WAI - Data Science Portfolio
---

# CHAN KA WAI

I am a University of Macau data science student in CISC7204. I use Python to turn raw
tables into reproducible analyses and explain what the results do and do not support.

[Semester project](semester-project/) · [Earlier coursework](earlier-work/) ·
[Individual code and notebooks](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project) ·
[Semester reflection](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/reflection/) · [Earlier reflection](REFLECTION.html) ·
[Course assignments](https://github.com/Kelvin-Chan-Ka-Wai/CISC7204-mc649337-2026GitHub) ·
[GitHub profile](https://github.com/Kelvin-Chan-Ka-Wai)

## Technical Skills

| Area | Tools and methods |
|---|---|
| Data wrangling | pandas, NumPy, grouping, missing values and data-quality checks |
| Visualisation | Bokeh, matplotlib, interactive filters and labelled charts |
| Modelling | scikit-learn, grouped validation, threshold selection and model evaluation |
| Reproducibility | Jupyter, pinned dependencies, Git and GitHub Pages |

## Semester Project: Hotel Booking Cancellation

**Question:** Can booking features rank cancellation risk, and will the model transfer to a
different hotel dataset? **Status:** Completed, Team 04.

The full-feature forest achieved F1 **0.7918** on the main holdout. In a separate test of the
nine-feature forest, ROC-AUC fell from **0.7946** internally to **0.6759** externally. The
transfer result does not establish that the model is ready to use at booking time.

[Read the report and see all three figures](semester-project/) |
[Team 04 code and notebooks](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037)

![Internal and external performance for the nine-feature forest](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/06_internal_vs_external.png)

## Project Showcase

**Visual analytics of population density, car prices and Olympic performance.** Can
interactive charts make convergence, skew and medal efficiency easier to interpret?
**Status:** Completed, earlier coursework.

The population density gap between Germany and Switzerland narrowed from **72.7** to
**23.9 people per km²** between 1961 and 2015. The other charts show why the median matters
for car prices and why athlete medal credits are not official Olympic medal-event totals.

[Read the three analyses and reproduction guide](earlier-work/) |
[Individual analysis repository](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project)

![Population density trends in Germany and Switzerland, 1961 to 2015](earlier-work/figures/population_density_germany_switzerland.png)
