---
title: Earlier Coursework Reflection
permalink: /REFLECTION.html
---

# Earlier Coursework Reflection

[Portfolio home](./) | [Visual analytics](earlier-work/) | [Earlier review](REVIEW.html)

- **Live portfolio:** [GitHub Pages](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/)
- **Individual project repository:** [data-science-project](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project)

## Reflection (~200 words)

My portfolio demonstrates two skills: using Python to make results reproducible and explaining
what those results mean to someone who did not run the analysis. In my visual analytics work, I
used pandas and Bokeh to compare changes in population density, show why the median helps
explain a skewed car-price distribution, and explore the relationship between Olympic delegation
size and athlete medal credits. The portfolio shows country-level results, without republishing
individual records. The notebooks, dependencies and figure generation are documented in my
project repository.

Each chart forced me to distinguish a useful summary from what the source can actually support.
The population comparison describes two national averages, not changes within each country.
The car-price chart puts the median beside the manufacturer means because a few luxury
brands can make the mean a poor description of a typical car. For the Olympic chart, I
distinguish athlete medal credits from official medal-event totals so that team sports are
not mistaken for multiple medal events.

My next step is to report uncertainty for the Olympic association. I would fit a simple
regression, inspect influential delegations, and compare the result with and without the
largest delegations before treating the observed correlation as a stable pattern.

## Feedback received and the commit that addresses it

A documented AI-assisted review, not confirmed classmate feedback, is recorded in
[`data-science-project/REVIEW.md`](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project/blob/main/REVIEW.md). It raised eight points: the page
stated no single purpose, two of the three findings had no figure on the page, the Olympic axes
contradicted the README, the figures had no units, the car figure hid the skew, `requirements.txt`
did not install, the promised CI did not exist, and the three named countries could not be
located on the chart.

Each point maps to a commit in `data-science-project`:

| Commit (40-character hash) | Repository | Addresses |
|---|---|---|
| `7de721e4f884485b0e867c9e974ba62d92e86c33` | data-science-project | axes, units, annotations, labelled countries, median line |
| `30b63b3efe3ca924cf5bee15b91e23d2ee88775a` | data-science-project | `requirements.txt` that would not install |
| `fda954d79fb5d0dafe1190f4c77b7c02aa3f5ce3` | data-science-project | the promised reproducibility check |
| `b33f24fc8a168e8deb07165574def5612ce11d9c` | data-science-portfolio | purpose above the fold, all three figures on the page |

## Checklist-length reflection (~100 words)

This portfolio demonstrates my ability to clean and aggregate public datasets with pandas, build
readable Bokeh visualisations, and explain findings with their limitations. I corrected figure
axes, added units and meaningful annotations, and checked the reported values against the data.
I also made the work reproducible: the datasets are committed, dependencies are pinned, the
notebooks execute without errors, and CI repeats that check on every push. My next improvement
is to add a regression model with confidence intervals to the Olympic analysis, so the observed
correlation includes an uncertainty range rather than being reported on its own.

*(101 words)*

## Responsible sharing check

- This portfolio shows only country-level Olympic results. The separate analysis repository has
  contained athlete-level public sports records; its data notes explain the upstream licence
  uncertainty. This portfolio update does not change that repository or rewrite history.

## Declaration of AI usage

The original portfolio used DeepSeek-V4.1-Flash for planning the page structure, checking
captions and drafting the earlier review response. OpenAI Codex helped reorganise this
earlier coursework. Neither tool is a classmate reviewer.
