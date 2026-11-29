---
title: Semester Project Reflection - Hotel Booking Cancellation
permalink: /semester-project/reflection/
---

# Semester Project Reflection

[Hotel cancellation report](../) | [Peer review and response](../review/) | [Portfolio home](../../)

- **Live portfolio:** [CHAN KA WAI's data science portfolio](../../)
- **Project repository:** [data-science-project](https://github.com/Kelvin-Chan-Ka-Wai/data-science-project)
- **Original team work:** [Pinned Team 04 archive](https://github.com/liuhaixiang-um/cisc7204-Class_D-Team_04/tree/7946a263891c786f1602ded5d619c06ba6a1d037)

## Reflection

As Team 04's scribe and presenter, I documented decisions, prepared the final deck and
explained the results. In the presentation, I traced 76.1% precision to the 1,961
cancellations among 2,577 flagged bookings. That helped me articulate what the model does
and what staff would experience: 616 flagged bookings did not cancel, and 415 actual
cancellations were missed. The original training and evaluation were shared team work.

Liu Haixiang's feedback pushed me to connect those counts to a decision. I compared alert
rules under several hypothetical costs and showed how a lower threshold catches more
cancellations but increases the workload. I also compared the full and nine-feature forests
on the same holdout, removing training rows that shared a nine-feature profile with the
holdout. This separates the effect of changing the available features from the original
split difference. I documented both tests in a browser report with three figures and
linked results so a reader can check the claims without replaying the original notebook.

My next step is to define what is known when a reservation is made and test a fixed alert
rule at a different property in a later period. I would track calibration, alert workload
and whether staff actions actually reduce empty rooms before recommending deployment.

## Rubric Evidence

| Criterion | Evidence |
|---|---|
| Project organisation (15) | Separate earlier and semester project areas; the report points to pinned original code, notebooks and the aggregate follow-up |
| README and reproducibility (25) | [Report](../) documents the question, data sources and usage, method, limitations, dependencies and rerun commands |
| Analysis and visualisations (20) | Three labelled figures, the cost scenario table and the matched-split result table |
| Portfolio content and presentation (15) | [Homepage](../../) introduces my skills; the report states the title, question, findings, links and status |
| Pages deployment and testing (15) | Browser report, three figures, downloadable results and [peer-feedback changes](../review/) |
| Submission and responsible sharing (10) | Two URLs and this reflection; only aggregate follow-up outputs are published here. Moodle registration is a separate step. |

OpenAI Codex assisted with the follow-up script and documentation. The feedback in the
review log is attributed to Liu Haixiang as supplied by the portfolio author.
