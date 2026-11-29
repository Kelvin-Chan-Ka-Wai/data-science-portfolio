---
title: Semester Project Peer Review and Response
permalink: /semester-project/review/
---

# Semester Project Peer Review and Response

[Hotel cancellation report][report] | [Semester reflection][reflection] | [Portfolio home][portfolio]

**Reviewer:** Liu Haixiang, Team 04. The three points below paraphrase the feedback supplied
for this portfolio update. No student number or private message is published.

**Implementation:** [Portfolio commit `639f61549500afb2fffb6f0943180e96608599b9`](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/commit/639f61549500afb2fffb6f0943180e96608599b9).
The original evaluation remains pinned to
[Team 04 revision `7946a263`](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037).

| Feedback | Response | Verification |
|---|---|---|
| Connect the threshold to business value rather than only reporting false positives. | Added the third figure, a cost curve for three illustrative ratios. Compared the frozen F1 rule with a development-selected rule and with alert-all and alert-none baselines. | The frozen 0.47 rule reproduces 616 false alerts and 415 misses. At cost ratio 3, the tested 0.35 rule costs 24.50 vs 25.65 units per 100, with 376 additional alerts. [Cost table][cost]. |
| Isolate feature ablation from the split difference. | Refit both forests with identical hyperparameters and the original main holdout. Removed from the shared training set any rows with a nine-feature signature seen in the holdout. | Both models used 23,259 training rows and 7,254 holdout rows, with zero overlapping reduced signatures after purging. ROC-AUC: 0.9276 vs 0.7967. [Ablation table][ablation]. |
| Improve browser access and distinguish the frozen run from later edits. | Added a GitHub Pages report with three figures, accessible text and downloadable aggregate tables; retained the original executed notebook upstream. The portfolio snapshot and original frozen run have separate identifiers. | [Browser report][report], [original executed notebook](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/blob/7946a263891c786f1602ded5d619c06ba6a1d037/notebooks/01_project_rerun.ipynb) and [portfolio tag](https://github.com/Kelvin-Chan-Ka-Wai/data-science-portfolio/tree/hotel-cancellation-v1.0.0). |

The five inputs used by the follow-up match their Git blob hashes at the pinned revision.
The team archive's provenance check passed 91 checks. The cost assumptions are not actual
hotel prices; the ablation is retrospective and does not replace the external evaluation.

[report]: https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/
[reflection]: https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/reflection/
[portfolio]: https://kelvin-chan-ka-wai.github.io/data-science-portfolio/
[cost]: https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/results/threshold-cost.csv
[ablation]: https://kelvin-chan-ka-wai.github.io/data-science-portfolio/semester-project/results/matched-ablation.csv
