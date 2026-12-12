# Step 8 report: detector robustness over seeds

GPU available: True. Seeds: [42, 43, 44, 45, 46]. Bootstrap resamples: 1000.

Embedding + XGBoost and the fine-tuned transformer were trained once per seed. The heuristics and TF-IDF + logistic regression have no randomness in training, so they were run once (seed 42); their SD is 0 by construction.

## F1, mean ± SD over seeds

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_vigil | 0.039 | 0.019 | 0.022 | 0.161 | 0.058 | 0.037 | 0.037 |
| heuristic_vigil_nocase | 0.052 | 0.019 | 0.022 | 0.202 | 0.058 | 0.073 | 0.037 |
| heuristic_dataset_informed | 0.872 | 0.842 | 0.840 | 0.939 | 0.872 | 0.954 | 0.882 |
| tfidf_logreg | 0.862 | 0.768 | 0.788 | 0.699 | 0.664 | 0.672 | 0.708 |
| embedding_xgboost | 0.749 ± 0.012 | 0.713 ± 0.010 | 0.729 ± 0.019 | 0.801 ± 0.017 | 0.643 ± 0.039 | 0.675 ± 0.025 | 0.605 ± 0.018 |
| finetuned_transformer | 0.976 ± 0.006 | 0.931 ± 0.005 | 0.962 ± 0.017 | 0.954 ± 0.016 | 0.853 ± 0.053 | 0.950 ± 0.026 | 0.883 ± 0.022 |

## Recall, mean ± SD over seeds

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_vigil | 0.020 | 0.010 | 0.011 | 0.088 | 0.030 | 0.019 | 0.019 |
| heuristic_vigil_nocase | 0.027 | 0.010 | 0.011 | 0.112 | 0.030 | 0.038 | 0.019 |
| heuristic_dataset_informed | 0.793 | 0.741 | 0.756 | 0.902 | 0.780 | 0.981 | 0.849 |
| tfidf_logreg | 0.873 | 0.668 | 0.844 | 0.556 | 0.510 | 0.792 | 0.642 |
| embedding_xgboost | 0.759 ± 0.067 | 0.608 ± 0.020 | 0.782 ± 0.054 | 0.746 ± 0.036 | 0.488 ± 0.047 | 0.740 ± 0.047 | 0.649 ± 0.132 |
| finetuned_transformer | 0.976 ± 0.010 | 0.889 ± 0.009 | 0.960 ± 0.048 | 0.930 ± 0.033 | 0.749 ± 0.087 | 0.996 ± 0.008 | 0.815 ± 0.056 |

## Recall at 1% FPR, mean ± SD over seeds

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_vigil | 0.020 | 0.010 | 0.011 | 0.088 | 0.030 | 0.019 | 0.019 |
| heuristic_vigil_nocase | 0.027 | 0.010 | 0.011 | 0.112 | 0.030 | 0.038 | 0.019 |
| heuristic_dataset_informed | 0.447 | 0.341 | 0.400 | 0.624 | 0.386 | 0.755 | 0.472 |
| tfidf_logreg | 0.700 | 0.502 | 0.567 | 0.488 | 0.378 | 0.566 | 0.377 |
| embedding_xgboost | 0.305 ± 0.022 | 0.261 ± 0.027 | 0.400 ± 0.030 | 0.272 ± 0.045 | 0.238 ± 0.044 | 0.389 ± 0.097 | 0.238 ± 0.054 |
| finetuned_transformer | 0.964 ± 0.015 | 0.871 ± 0.010 | 0.944 ± 0.026 | 0.900 ± 0.029 | 0.788 ± 0.039 | 0.992 ± 0.010 | 0.815 ± 0.031 |

## False-positive rate, mean ± SD over seeds

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_vigil | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| heuristic_vigil_nocase | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| heuristic_dataset_informed | 0.022 | 0.022 | 0.022 | 0.022 | 0.022 | 0.022 | 0.022 |
| tfidf_logreg | 0.128 | 0.083 | 0.150 | 0.039 | 0.072 | 0.167 | 0.050 |
| embedding_xgboost | 0.222 ± 0.080 | 0.110 ± 0.025 | 0.184 ± 0.074 | 0.132 ± 0.020 | 0.073 ± 0.020 | 0.134 ± 0.043 | 0.144 ± 0.079 |
| finetuned_transformer | 0.020 ± 0.016 | 0.022 ± 0.004 | 0.018 ± 0.014 | 0.021 ± 0.008 | 0.008 ± 0.017 | 0.030 ± 0.019 | 0.009 ± 0.008 |

## 95% bootstrap confidence interval of F1 (seed 42 run)

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_vigil | 0.039 [0.000, 0.089] | 0.019 [0.000, 0.053] | 0.022 [0.000, 0.071] | 0.161 [0.095, 0.227] | 0.058 [0.031, 0.088] | 0.037 [0.000, 0.118] | 0.037 [0.000, 0.118] |
| heuristic_vigil_nocase | 0.052 [0.013, 0.105] | 0.019 [0.000, 0.053] | 0.022 [0.000, 0.071] | 0.202 [0.127, 0.274] | 0.058 [0.031, 0.088] | 0.073 [0.000, 0.172] | 0.037 [0.000, 0.118] |
| heuristic_dataset_informed | 0.872 [0.830, 0.910] | 0.842 [0.799, 0.881] | 0.840 [0.773, 0.893] | 0.939 [0.914, 0.962] | 0.872 [0.849, 0.895] | 0.954 [0.905, 0.991] | 0.882 [0.808, 0.945] |
| tfidf_logreg | 0.862 [0.818, 0.900] | 0.768 [0.720, 0.814] | 0.788 [0.717, 0.849] | 0.699 [0.646, 0.757] | 0.664 [0.623, 0.700] | 0.672 [0.569, 0.754] | 0.708 [0.604, 0.800] |
| embedding_xgboost | 0.735 [0.672, 0.796] | 0.713 [0.653, 0.766] | 0.733 [0.656, 0.796] | 0.784 [0.735, 0.832] | 0.701 [0.663, 0.735] | 0.650 [0.545, 0.745] | 0.574 [0.444, 0.685] |
| finetuned_transformer | 0.980 [0.962, 0.994] | 0.934 [0.908, 0.957] | 0.956 [0.922, 0.984] | 0.968 [0.950, 0.984] | 0.930 [0.913, 0.946] | 0.955 [0.909, 0.990] | 0.902 [0.829, 0.957] |

## Is the transformer really better? Paired bootstrap of the F1 difference

For each setting: transformer F1 minus the other detector's F1 on the same resampled test reviews (seed 42 for both). An interval that does not include 0 means the difference is unlikely to be chance from the choice of test reviews.

| compared_with | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| heuristic_dataset_informed | +0.108 [+0.066, +0.158] | +0.092 [+0.058, +0.124] | +0.117 [+0.052, +0.185] | +0.029 [+0.003, +0.053] | +0.058 [+0.036, +0.079] | +0.001 [-0.056, +0.055] | +0.020 [-0.084, +0.113] |
| tfidf_logreg | +0.118 [+0.077, +0.165] | +0.166 [+0.121, +0.213] | +0.168 [+0.106, +0.233] | +0.269 [+0.215, +0.327] | +0.266 [+0.231, +0.305] | +0.283 [+0.195, +0.372] | +0.194 [+0.094, +0.299] |
| embedding_xgboost | +0.245 [+0.184, +0.306] | +0.220 [+0.170, +0.268] | +0.223 [+0.156, +0.299] | +0.184 [+0.142, +0.232] | +0.230 [+0.195, +0.262] | +0.305 [+0.210, +0.402] | +0.327 [+0.207, +0.457] |

## Time per run (mean seconds)

| detector | seconds_total |
|---|---|
| heuristic_vigil | 0.006 |
| heuristic_vigil_nocase | 0.045 |
| heuristic_dataset_informed | 0.147 |
| tfidf_logreg | 0.462 |
| embedding_xgboost | 6.768 |
| finetuned_transformer | 83.965 |
