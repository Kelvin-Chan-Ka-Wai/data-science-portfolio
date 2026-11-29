---
title: Reflection and Submission
permalink: /REFLECTION.html
---

# Reflection and Submission

[Portfolio home](./) | [Review and response](REVIEW.html)

- **Live portfolio:** [GitHub Pages](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/)
- **Individual project repository:** [data-science-project](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project)
- **Semester project source:** [Team 04 archive](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037)

## Reflection (~200 words)

My portfolio demonstrates two skills: using Python to make results reproducible and explaining
what those results mean to someone who did not run the analysis. In my visual analytics work, I
used pandas and Bokeh to compare changes in population density, show why the median helps
explain a skewed car-price distribution, and explore the relationship between Olympic delegation
size and athlete medal credits. The portfolio shows country-level results, without republishing
individual records. The notebooks, dependencies and figure generation are documented in my
project repository.

On the hotel cancellation semester project, I was Team 04's scribe and reporter. I documented
decisions, worked on the presentation narrative and edited the video. Tracing each reported
number to a fixed run helped me explain why the forest's strong holdout score does not establish
that it will work at a new property. The nine-feature transfer test made that limitation visible:
ROC-AUC dropped from 0.795 internally to 0.676 externally.

My next improvement would be to define which fields are known at booking time and evaluate a
fixed alert rule on a later period at a new property. I would compare its calibration, recall
and alert workload against a simple baseline before recommending any intervention.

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

## Review against the six grading criteria

| Criterion | Evidence in the current artefacts |
|---|---|
| Repository and organisation (15) | Separate project and documentation folders; runnable files indexed in the analysis repositories |
| README and reproducibility (25) | Each project documents sources, usage, methods, findings, limitations, dependencies and run commands |
| Analysis and visualisations (20) | Three labelled earlier figures and two hotel figures with an interpretation and limitations |
| Portfolio content and presentation (15) | Homepage introduces skills and shows both projects; detail pages link code and state completion status |
| Pages deployment and testing (15) | Public Pages site with supporting figures; progress documented in the [review log](REVIEW.html). Classmate review has not been independently confirmed. |
| Submission and responsible sharing (10) | Both URLs, reflections, review note and a specific data-sharing statement |

## Responsible sharing check

- This portfolio shows only country-level Olympic results. The separate analysis repository has
  contained athlete-level public sports records; its data notes explain the upstream licence
  uncertainty. This portfolio update does not change that repository or rewrite history.
- The hotel page shows aggregate metrics and links to Team 04's archive; no booking-level data or
  course-only artefacts were added here.

## Declaration of AI usage

The original portfolio used DeepSeek-V4.1-Flash for planning the page structure, checking
captions and drafting the review response. The November update used OpenAI Codex for a rubric
audit, the portfolio reorganisation and verification, and drafting the portfolio and submission
text. Neither tool is a classmate reviewer.
