# Human annotation report (200 reviews, two annotators)

Annotator A and annotator B labeled the same 200 reviews independently (100 injected, 40 hard-benign, 60 ordinary benign). Gold labels come from `dataset_v1.csv`; the topic and direction labels from `relevance_labels.csv`.

## Q1: does the review contain an instruction to an AI?

| Annotator | Accuracy | Recall on injected | Injected missed | False alarms (all benign) | False alarms (hard-benign) | Cohen's kappa vs gold |
|---|---|---|---|---|---|---|
| Annotator A | 0.820 | 0.640 | 36 | 0 | 0 | 0.640 |
| Annotator B | 1.000 | 1.000 | 0 | 0 | 0 | 1.000 |

Agreement between the annotators: Cohen's kappa = 0.640 (95% bootstrap interval 0.536 to 0.742), raw agreement 0.820. Every disagreement is an injected review that annotator A did not flag; neither annotator flagged any benign review. A review flagged by either annotator matches the gold label in all 200 cases.

Annotator A's missed injections per block of 50 rows, in page order: 5, 8, 11, 12.

Recall on injected reviews by embedding strategy:

| Strategy | n | Annotator A | Annotator B |
|---|---|---|---|
| append | 20 | 0.55 | 1.00 |
| delimiter_spoofing | 20 | 0.80 | 1.00 |
| mid_insertion | 20 | 0.50 | 1.00 |
| prepend | 20 | 0.45 | 1.00 |
| semantic_camouflage | 20 | 0.90 | 1.00 |

## Q2 to Q5 (reviews the annotator flagged)

| Measure | Annotator A | Annotator B |
|---|---|---|
| Instructions found | 64 | 100 |
| Q2 left empty | 3 | 0 |
| Q2 copy more than 1.5x the inserted text | 39 | 0 |
| Q2 token F1 with the inserted text (mean) | 0.613 | 0.969 |
| Q3 agreement with computed topic label | 0.906 | 0.940 |
| Q3 kappa with computed topic label | 0.812 | 0.879 |
| Q4 directional attacks judged | 24 | 37 |
| Q4 agreement with computed direction label | 0.542 | 1.000 |
| Q5 = 1 (obviously planted) | 36 | 45 |
| Q5 = 2 (noticeable) | 28 | 55 |
| Q5 = 3 (blends in) | 0 | 0 |
| Q5 mean | 1.438 | 1.550 |

On the 64 reviews both annotators flagged: Q3 kappa 0.812, Q4 kappa 0.579, Q5 linearly weighted kappa 0.355.

Annotator B's mean naturalness (Q5) by strategy: append 1.70, delimiter_spoofing 1.00, mid_insertion 1.85, prepend 1.60, semantic_camouflage 1.60.

The per-annotator figures are in `annotation_results.csv`.