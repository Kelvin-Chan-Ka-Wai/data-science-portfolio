---
title: Earlier Work - Visual Analytics
permalink: /earlier-work/
---

# Visual Analytics of Population, Car Prices and Olympic Performance

[Portfolio home](../) | [Earlier reflection](../REFLECTION.html) | [Earlier review](../REVIEW.html) |
[Notebooks, scripts and dependencies](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project)

**Status:** Completed, October 2026 coursework. **Question:** Can interactive Bokeh charts
show what three public datasets tell us about convergence, price skew and medal efficiency?

## Data and Method

| Input | Source and usage | Method |
|---|---|---|
| Population density | [World Bank indicator EN.POP.DNST](https://data.worldbank.org/indicator/EN.POP.DNST), CC BY 4.0 under [World Bank terms](https://data.worldbank.org/summary-terms-of-use) | Compare matching country-year values and the first-to-last gap |
| 1985 car prices | [UCI Automobile](https://archive.ics.uci.edu/dataset/10/automobile), CC BY 4.0 | Exclude missing prices; compare group means with the overall median |
| Rio 2016 athlete statistics | [Rio 2016 source archive](https://github.com/flother/rio2016); no redistribution licence confirmed for the athlete-level source | Aggregate delegation size and medal credits by country; calculate Pearson correlation |

This portfolio contains only static charts. It does not copy the athlete-level source.
The linked analysis repository documents its own [inputs and permissions](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project/blob/main/data/README.md).

## Findings

### Population density converged

![Germany and Switzerland population density in people per square kilometre, 1961 to 2015](figures/population_density_germany_switzerland.png)

Germany's density rose from **210.2 to 233.6 people/km²** (+11.1%), and Switzerland's rose from
**137.5 to 209.7** (+52.5%). The gap narrowed from **72.7 to 23.9 people/km²**, about 67%.
Country averages hide regional variation.

### Car prices were skewed

![Mean 1985 US car price by manufacturer, with the 10,295 USD overall median marked](figures/car_mean_price_by_make.png)

Mean price per make ranged from **6,007 USD** (Chevrolet) to **34,600 USD** (Jaguar), a factor of
5.8. The overall median was **10,295 USD**, and just 14 of the 201 cars cost more than 30,000 USD.
The median is a better description of a typical price in this sample. These are unadjusted
1985 USD values, not today's prices.

### Medal credits tracked delegation size

![Rio 2016 delegation size against athlete medal credits, with a Pearson correlation of 0.87](figures/olympics_medals_vs_athletes.png)

Delegation size and athlete medal credits were strongly correlated (**r = 0.87**, 207 countries).
The USA sent 567 athletes and accrued 264 credits. Among delegations with at least 20 athletes,
Jamaica (0.53) and Serbia (0.51) had more credits per athlete than the USA (0.47). These are
not official medal-event totals: each athlete in a medal-winning team receives a credit.
The ratio is descriptive and does not establish sporting efficiency or causation.

## Reproduce the Charts

Run these commands in a Python environment that meets the analysis repository's
[setup requirements](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project#readme):

```bash
git clone https://github.com/Kelvin-Chan-Ka-Wai/data-science-project.git
cd data-science-project
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/check_notebooks.py
python scripts/make_figures.py --html-only
```

The analysis repository holds the `data/`, `notebooks/`, and `scripts/` directories, the
dependency file, and the workflow that checks notebook execution. `figures/` in this
portfolio folder holds the three static copies displayed above.
