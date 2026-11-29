---
title: Semester Project - Hotel Booking Cancellation
permalink: /semester-project/
---

# Hotel Booking Cancellation Prediction

[Portfolio home](../)

**Status:** Completed, CISC7204 Class D, Team 04. **Question:** Can booking characteristics
rank cancellation risk, and how well does a model trained on one dataset transfer to another?

| Project link | What you can inspect |
|---|---|
| [Live semester-project showcase](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/) | Findings, two labelled figures and the scope of my contribution |
| [Semester-project folder on GitHub](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/tree/main/semester-project) | Case-study source and the three-row aggregate results CSV |
| [Team 04 source and notebooks](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037) | Pinned team archive with run instructions, protocol and full evaluation outputs |

**My contribution:** As team scribe and presenter, I was responsible for meeting minutes,
the decision log, the final deck and presenting the results. I explained how the model's
holdout precision follows from its confusion matrix and distinguished that result from the
transfer test. Model fitting and evaluation were team work.

## Data and Method

| Input | Source | Use |
|---|---|---|
| A: Hotel Reservations (36,275 bookings) | [Kaggle: Hotel Reservations Classification](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset) | Grouped development and internal holdout |
| B: Hotel Booking Demand (119,390 bookings) | [Kaggle: Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) | External test only |

Both Kaggle listings report [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The team's [source manifest](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/data/source_manifest.json)
records the exact inputs, hashes and the mirror used for dataset A. This portfolio publishes
summary metrics and links to the team's figures; it does not copy raw bookings, individual
predictions, workbooks, slides or private meeting materials.

Team 04 compared logistic regression, a decision tree and a random forest. Grouped splits
kept rows with identical predictors together. The team chose thresholds from out-of-fold
development predictions to maximize F1, then applied them to the holdout. A separate forest
was fitted on nine comparable features for the transfer test. Neither model was tuned on B.

## Findings

![F1 and ROC-AUC for three classifiers on the grouped main holdout](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/02_holdout_model_comparison.png)

**Figure 1. Main holdout.** The full-feature forest scored **F1 0.7918** and
**ROC-AUC 0.9289** on 7,254 bookings. At threshold 0.47 it flagged 2,577 bookings:
**1,961 canceled (76.1% precision)** and 616 did not. It missed another 415 cancellations.
See the `Forest` / `OOF_tuned` row in the
[main holdout CSV](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/main_metrics_python_check.csv).

![Internal and external F1 and ROC-AUC for the nine-feature forest](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/06_internal_vs_external.png)

**Figure 2. Transfer test.** At fixed threshold 0.43, the nine-feature forest scored
**ROC-AUC 0.7946** on 7,255 internal bookings and **0.6759** on 119,390 external bookings.
The [transfer CSV](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/external_metrics_python_check.csv)
contains both rows. This is a separate fit and split from Figure 1.

**Limitations:** The datasets differ in field definitions, cancellation labels and when
predictors were recorded. The model may not have the same inputs at booking time. The
external result is a stress test, not a deployment guarantee or a causal finding. A decision
threshold should also account for staff capacity and the cost of intervening unnecessarily.

## Reproduce the Analysis

The pinned team revision contains `data/source_manifest.json`, source code and notebooks,
`requirements.lock.txt`, and the archived run `20261110T034047Z_full_seed42`. To replay the
saved results, use Python 3.12 or newer and follow the archive's setup:

```bash
git clone https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04.git
cd cisc7204-Class_D-Team_04
git checkout --detach 7946a263891c786f1602ded5d619c06ba6a1d037
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock.txt
python verify_provenance.py
python run_notebook.py
```

`run_notebook.py` replays the frozen run by default. For a full retrain, the team documents
`HOTEL_RESUME_RUN= python run_notebook.py` in its README. The two CSVs above support a quick
check without replaying. [`results/metrics.csv`](results/metrics.csv) is this portfolio's
three-row excerpt of the headline counts and scores, rounded to four decimal places.

**Result checks:** Each excerpt row matches its named source row. The four confusion counts
sum to the stated sample size for each split, and dividing true positives by all flagged
bookings reproduces the reported precision.
