---
title: Semester Project - Hotel Booking Cancellation
permalink: /semester-project/
---

# Hotel Booking Cancellation Prediction

[Portfolio home](../) | [Semester reflection](reflection/) | [Peer review and response](review/)

**Status:** Completed, CISC7204 Class D, Team 04. **Question:** Can booking characteristics
rank cancellation risk, and how well does a model trained on one dataset transfer to another?

| Project link | What you can inspect |
|---|---|
| [Live semester-project showcase](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/) | Browser report with three figures, findings and the scope of my contribution |
| [Semester-project folder on GitHub](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/tree/main/semester-project) | Case-study source, reflection, review and aggregate results |
| [Team 04 source and notebooks](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037) | Pinned team archive with run instructions, protocol and full evaluation outputs |
| [Frozen notebook on GitHub](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/notebooks/01_project_rerun.ipynb) | The team's original executed notebook, kept separate from the browser report |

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

### Thresholds and Business Trade-offs

![Three cost curves for missed cancellations costing one, three, or ten times a false alert; selected thresholds decrease from 0.50 to 0.35 to 0.13](results/threshold-cost.png)

**Figure 3. Illustrative alert cost.** The cost per 100 bookings is `100 × (FP + ratio × FN) / n`.
One unit is the incremental cost of an unnecessary alert, such as an extra review or an
overbooking penalty if an alert triggers an extra sale. The ratio expresses the incremental
loss from missing an avoidable empty room, after allowing for what an alert can realistically
recover. These are scenarios, not prices or measured savings. Panels use different y-axis scales.

Thresholds were selected on the frozen development out-of-fold predictions, then scored on the
same 7,254 holdout bookings as Figure 1. The holdout curves show sensitivity; their minima were
not used to pick the thresholds. At ratio 3, lowering the alert threshold from 0.47 to 0.35
would flag **376 more bookings**, catch **115 more cancellations**, and generate **261 more false
alerts**. Estimated cost falls from **25.65 to 24.50 units per 100 bookings**.

| Miss cost / false alert cost | Selected threshold | Holdout alerts | Cost / 100 | Cost / 100 at 0.47 |
|---:|---:|---:|---:|---:|
| 1× | 0.50 | 2,491 | 14.10 | 14.21 |
| 3× | 0.35 | 2,953 | 24.50 | 25.65 |
| 10× | 0.13 | 4,575 | 38.81 | 65.70 |

[Download the counts and the alert-all and alert-none comparisons](results/threshold-cost.csv).

### Matched-Split Feature Ablation

The original reduced fit and full fit use different group definitions and splits. This new
test keeps the **same 7,254 original main holdout rows** for both fits. It excludes 5,762
development rows with nine-feature profiles also seen in the holdout, leaving the same
**23,259 development rows** for both. The two forests use identical hyperparameters and
the pre-existing threshold of 0.47. No holdout tuning was done.

| Feature set | ROC-AUC | Average precision | F1 at 0.47 |
|---|---:|---:|---:|
| 22 full features | 0.9276 | 0.8842 | 0.7849 |
| 9 shared features | 0.7967 | 0.6619 | 0.6287 |

The **0.1309 ROC-AUC gap** is no longer confounded by different test cases or different
training membership. This fixed-parameter retrospective check does not estimate how well a
separately tuned nine-feature model would perform. The shared purging rule also changes the
training distribution compared with the original full run. [Download the ablation metrics](results/matched-ablation.csv).

**Limitations:** The datasets differ in field definitions, cancellation labels and when
predictors were recorded. The model may not have the same inputs at booking time. The
external result is a stress test, not a deployment guarantee or a causal finding. A decision
threshold should also account for staff capacity, actual room revenue and penalties, the
probability an intervention is effective, and the cost of acting on correct alerts.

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
