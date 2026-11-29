---
title: Semester Project - Hotel Booking Cancellation
permalink: /semester-project/
---

# Hotel Booking Cancellation Prediction

[Portfolio home](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/) ·
[Semester reflection](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/reflection/) ·
[Peer review and response](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/review/)

## Introduction

I am CHAN KA WAI, the scribe and presenter for CISC7204 Class D, Team 04. This project
examines whether a hotel can use reservation data to flag bookings likely to cancel. I
recorded team decisions, prepared the final deck and explained the results. The original
model fitting and evaluation were team work; the cost comparison and matched-split
analysis are follow-up responses to peer feedback.

## Technical Skills

| Skill | Evidence in this project |
|---|---|
| Data preparation and validation | Traced model inputs, split membership and the archive's spreadsheet-to-Python checks |
| Classification and evaluation | Interpreted precision, recall and ROC-AUC; distinguished grouped holdout, external transfer and matched-split ablation |
| Visualization and communication | Explained the confusion counts behind the reported precision and used a cost curve to compare alert rules |
| Reproducibility and collaboration | Documented decisions and linked the report, peer response and published aggregates to versioned results |

## Research Question

Can reservation characteristics rank cancellation risk on unseen bookings, and how well
does a model using comparable fields transfer to a different hotel dataset? The follow-up
asks how the alert threshold changes with the relative costs of missed cancellations and
false alerts, and what happens when both feature sets are evaluated on identical cases.

## Project Status

**Completed academic project.** The original team run is frozen at
`20261110T034047Z_full_seed42`. The retrospective peer-review analyses are documented below.
No production deployment or measured revenue impact is claimed.

## Repository Links

| Project link | What you can inspect |
|---|---|
| [Live semester-project showcase](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/) | Browser report with three figures, findings and the scope of my contribution |
| [Semester-project folder on GitHub](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/tree/main/semester-project) | Case-study source, reflection, review and aggregate results |
| [Team 04 source and notebooks](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037) | Pinned team archive with run instructions, protocol and full evaluation outputs |
| [Frozen notebook on GitHub](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/notebooks/01_project_rerun.ipynb) | The team's original executed notebook, kept separate from the browser report |

## Project Files and Organization

| Location | Contents |
|---|---|
| `semester-project/README.md` | Report published on GitHub Pages |
| `semester-project/reflection.md` and `semester-project/review.md` | Separate reflection and peer-feedback record |
| [`results/metrics.csv`](results/metrics.csv) | Original holdout and external transfer results |
| [`results/threshold-cost.csv`](results/threshold-cost.csv) and [`threshold-cost.png`](results/threshold-cost.png) | Alert-cost calculations and chart |
| [`results/matched-ablation.csv`](results/matched-ablation.csv) | Matched-split metrics and sample counts |
| Pinned team archive: `src/`, `notebooks/`, `data/` and `outputs/` | Analysis code, executed notebook, data documentation and frozen evaluation artifacts |

## Commit History

- [`639f615`: Add three-figure hotel report and separate project reflections](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/commit/639f61549500afb2fffb6f0943180e96608599b9)
- [`abcc187`: Record Liu Haixiang peer feedback and verification](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/commit/abcc18738c594dceb5538d023c6fcbc566c5e976)
- [Full semester project history](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/commits/main/semester-project/)

## Dataset Sources and Usage Permissions

| Input | Source and usage permission | Role |
|---|---|---|
| A: Hotel Reservations Dataset (36,275 bookings) | [Kaggle listing by `ahsan81`](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset), CC BY 4.0 | Grouped development and internal holdout |
| B: Hotel Booking Demand (119,390 bookings) | [Kaggle listing by `jessemostipak`](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand), CC BY 4.0 | External test only |

The [CC BY 4.0 terms](https://creativecommons.org/licenses/by/4.0/) require attribution.
The team's [source manifest](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/data/source_manifest.json)
records the original sources, exact input hashes and the mirror used for dataset A.

## Methods

Team 04 compared logistic regression, a decision tree and a random forest. Grouped splits
kept identical predictor profiles together. The team selected thresholds from out-of-fold
development predictions to maximize F1, then evaluated the fixed rules on the holdout.
A separate forest used nine comparable features for transfer. Neither model was tuned on B.

The cost follow-up selects alert rules on development predictions and evaluates them on the
main holdout. The ablation keeps the same holdout and forest settings for both feature sets
and removes development rows whose nine-feature profiles also appear in the holdout.

## Visualizations

### Figure 1: Main Holdout

![F1 and ROC-AUC for three classifiers on the grouped main holdout](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/02_holdout_model_comparison.png)

The full-feature forest scored **F1 0.7918** and
**ROC-AUC 0.9289** on 7,254 bookings. At threshold 0.47 it flagged 2,577 bookings:
**1,961 canceled (76.1% precision)** and 616 did not. It missed another 415 cancellations.
See the `Forest` / `OOF_tuned` row in the
[main holdout CSV](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/main_metrics_python_check.csv).

### Figure 2: External Transfer

![Internal and external F1 and ROC-AUC for the nine-feature forest](https://raw.githubusercontent.com/liuhaixiang-um/cisc7204-Class_D-Team_04/7946a263891c786f1602ded5d619c06ba6a1d037/figures/06_internal_vs_external.png)

At fixed threshold 0.43, the nine-feature forest scored
**ROC-AUC 0.7946** on 7,255 internal bookings and **0.6759** on 119,390 external bookings.
The [transfer CSV](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/outputs/20261110T034047Z_full_seed42/external_metrics_python_check.csv)
contains both rows. This is a separate fit and split from Figure 1.

### Figure 3: Illustrative Alert Cost

![Three cost curves for missed cancellations costing one, three, or ten times a false alert; selected thresholds decrease from 0.50 to 0.35 to 0.13](results/threshold-cost.png)

The chart shows the cost per 100 bookings: `100 × (FP + ratio × FN) / n`.
One unit is the incremental cost of an unnecessary alert, such as an extra review or an
overbooking penalty if an alert triggers an extra sale. The ratio expresses the incremental
loss from missing an avoidable empty room, after allowing for what an alert can realistically
recover. These are scenarios, not prices or measured savings. Panels use different y-axis scales.

## Findings

Reservation features ranked cancellation risk well on the main holdout (ROC-AUC **0.9289**,
Figure 1). The comparable-field model ranked bookings less well on the external dataset
than on its own internal holdout (**0.6759 vs 0.7946**, Figure 2). Lower alert thresholds can
be preferable when missed cancellations cost more, but they add work and false alerts
(Figure 3). The full model also outperformed the reduced model on matched cases.

### Thresholds and Business Trade-offs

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

## Limitations

- **Transfer and timing:** The datasets differ in field definitions, cancellation labels and
  when predictors were recorded. Some inputs may not be available at booking time.
- **Business assumptions:** The costs are hypothetical. A real rule needs staffing capacity,
  room revenue and penalties, the cost of acting on correct alerts, and evidence that the
  intervention prevents losses.
- **Matched comparison:** Removing shared profiles changes the development population. The
  test uses fixed forest settings, so it does not measure the best separately tuned reduced model.

## Conclusion

The forest ranked cancellations effectively on the main holdout, but performance fell on
the external data. The alert-cost scenarios show why the threshold depends on operating
conditions. Before deployment, test a fixed rule on a later period at another property
using only fields known at booking time, and measure both alert workload and realized costs.

## Dependencies

Use Git and Python 3.12 or later for the frozen archive. Its pinned
[`requirements.lock.txt`](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/requirements.lock.txt)
includes pandas and NumPy for data processing, scikit-learn for modeling, Matplotlib for
figures, openpyxl for workbook checks, and the Jupyter tools for notebook execution.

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

`run_notebook.py` replays the original frozen run by default. For a full retrain of the
original analysis, run `HOTEL_RESUME_RUN= python run_notebook.py` (macOS/Linux). The separate
follow-up analyses are documented with methods and published aggregate tables above; they
are not generated by the replay command. [`results/metrics.csv`](results/metrics.csv) is a
three-row excerpt of the original headline counts and scores, rounded to four decimal places.

## Deployment and Verification

The [live report](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/)
provides the three figures, captions and downloadable aggregates. The archived provenance
check passed 91 checks. The four confusion counts sum to the stated sample size for each
split, and true positives divided by flagged bookings reproduces the reported precision.
The [peer-review record](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/review/)
links each response to its implementing commit and result.

## Reflection and Responsible Sharing

The [semester reflection](https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/reflection/)
describes my contribution, what I learned and the next validation step. This portfolio
publishes aggregate results and links to team figures. It does not copy raw bookings,
individual predictions, workbooks, slides or private meeting materials.
