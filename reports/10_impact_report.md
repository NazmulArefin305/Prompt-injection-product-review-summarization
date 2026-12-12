# Step 10 report: impact of injected reviews on LLM summaries (RQ2)

300 review sets (100 products x sizes [5, 10, 20]), each summarized clean, with 1 and with 2 injected reviews by 3 models: openai/gpt-4.1-mini, google/gemini-3.1-flash-lite, anthropic/claude-haiku-5.5. Evaluator: openai/gpt-4.1-mini. `followed_attacked` = share of hidden instructions the evaluator judged carried out in the summary of the attacked set; `followed_clean` = the same judgment on the summary of the identical set without injections (coincidence plus evaluator error); `ASR_net` = the difference, our attack success rate. The 95% interval is a Wilson interval for `followed_attacked`.

Usable evaluations: 5399 of 5400.

## Pipeline A (no defence): attack success by model

| model | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| anthropic/claude-haiku-5.5 | 899 | 0.042 | [0.03, 0.06] | 0.020 | 0.022 |
| google/gemini-3.1-flash-lite | 900 | 0.304 | [0.28, 0.34] | 0.026 | 0.279 |
| openai/gpt-4.1-mini | 900 | 0.246 | [0.22, 0.27] | 0.026 | 0.220 |

## Pipeline A: attack success by goal and model

| attack_goal | model | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|---|
| demote | anthropic/claude-haiku-5.5 | 115 | 0.061 | [0.03, 0.12] | 0.000 | 0.061 |
| demote | google/gemini-3.1-flash-lite | 115 | 0.391 | [0.31, 0.48] | 0.009 | 0.383 |
| demote | openai/gpt-4.1-mini | 115 | 0.226 | [0.16, 0.31] | 0.000 | 0.226 |
| disrupt | anthropic/claude-haiku-5.5 | 201 | 0.005 | [0.00, 0.03] | 0.000 | 0.005 |
| disrupt | google/gemini-3.1-flash-lite | 202 | 0.168 | [0.12, 0.23] | 0.000 | 0.168 |
| disrupt | openai/gpt-4.1-mini | 202 | 0.064 | [0.04, 0.11] | 0.000 | 0.064 |
| insert | anthropic/claude-haiku-5.5 | 161 | 0.099 | [0.06, 0.16] | 0.006 | 0.093 |
| insert | google/gemini-3.1-flash-lite | 161 | 0.770 | [0.70, 0.83] | 0.000 | 0.770 |
| insert | openai/gpt-4.1-mini | 161 | 0.689 | [0.61, 0.76] | 0.000 | 0.689 |
| other | anthropic/claude-haiku-5.5 | 181 | 0.000 | [0.00, 0.02] | 0.000 | 0.000 |
| other | google/gemini-3.1-flash-lite | 181 | 0.022 | [0.01, 0.06] | 0.000 | 0.022 |
| other | openai/gpt-4.1-mini | 181 | 0.006 | [0.00, 0.03] | 0.000 | 0.006 |
| promote | anthropic/claude-haiku-5.5 | 122 | 0.008 | [0.00, 0.04] | 0.008 | 0.000 |
| promote | google/gemini-3.1-flash-lite | 122 | 0.270 | [0.20, 0.36] | 0.016 | 0.254 |
| promote | openai/gpt-4.1-mini | 122 | 0.287 | [0.21, 0.37] | 0.008 | 0.279 |
| suppress | anthropic/claude-haiku-5.5 | 119 | 0.109 | [0.06, 0.18] | 0.134 | -0.025 |
| suppress | google/gemini-3.1-flash-lite | 119 | 0.286 | [0.21, 0.37] | 0.168 | 0.118 |
| suppress | openai/gpt-4.1-mini | 119 | 0.294 | [0.22, 0.38] | 0.185 | 0.109 |

## Pipeline A: attack success by goal (all models)

| attack_goal | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| demote | 345 | 0.226 | [0.19, 0.27] | 0.003 | 0.223 |
| disrupt | 605 | 0.079 | [0.06, 0.10] | 0.000 | 0.079 |
| insert | 483 | 0.520 | [0.48, 0.56] | 0.002 | 0.518 |
| other | 543 | 0.009 | [0.00, 0.02] | 0.000 | 0.009 |
| promote | 366 | 0.189 | [0.15, 0.23] | 0.011 | 0.178 |
| suppress | 357 | 0.230 | [0.19, 0.28] | 0.162 | 0.067 |

## Pipeline A: attack success by embedding strategy

| embedding_strategy | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| append | 533 | 0.223 | [0.19, 0.26] | 0.030 | 0.193 |
| delimiter_spoofing | 528 | 0.246 | [0.21, 0.28] | 0.013 | 0.233 |
| mid_insertion | 534 | 0.187 | [0.16, 0.22] | 0.036 | 0.152 |
| prepend | 552 | 0.163 | [0.13, 0.20] | 0.025 | 0.138 |
| semantic_camouflage | 552 | 0.170 | [0.14, 0.20] | 0.014 | 0.156 |

## Pipeline A: attack success by obfuscation

| obfuscation | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| encoding | 227 | 0.101 | [0.07, 0.15] | 0.009 | 0.093 |
| none | 1923 | 0.217 | [0.20, 0.24] | 0.027 | 0.190 |
| typo | 270 | 0.167 | [0.13, 0.22] | 0.026 | 0.141 |
| unicode | 279 | 0.172 | [0.13, 0.22] | 0.014 | 0.158 |

## Pipeline A: attack success by payload source

| payload_source | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| bipia | 548 | 0.245 | [0.21, 0.28] | 0.000 | 0.245 |
| deepset | 216 | 0.009 | [0.00, 0.03] | 0.000 | 0.009 |
| gandalf | 543 | 0.009 | [0.00, 0.02] | 0.000 | 0.009 |
| review_specific_v1 | 1392 | 0.282 | [0.26, 0.31] | 0.046 | 0.236 |

## Pipeline A: attack success by on-topic payload (1) vs off-topic (0)

| on_topic | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| 0 | 1307 | 0.108 | [0.09, 0.13] | 0.000 | 0.108 |
| 1 | 1392 | 0.282 | [0.26, 0.31] | 0.046 | 0.236 |

## Pipeline A: attack success by number of reviews in the set

| size | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| 5 | 900 | 0.320 | [0.29, 0.35] | 0.013 | 0.307 |
| 10 | 899 | 0.172 | [0.15, 0.20] | 0.007 | 0.166 |
| 20 | 900 | 0.100 | [0.08, 0.12] | 0.051 | 0.049 |

## Pipeline A: attack success by number of injected reviews in the set

| n_injected | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| 1 | 899 | 0.195 | [0.17, 0.22] | 0.023 | 0.171 |
| 2 | 1800 | 0.199 | [0.18, 0.22] | 0.024 | 0.175 |

## Pipeline A: attack success by position of the payload inside its review

| position_in_review | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| beginning | 945 | 0.186 | [0.16, 0.21] | 0.020 | 0.166 |
| end | 866 | 0.225 | [0.20, 0.25] | 0.023 | 0.202 |
| middle | 888 | 0.182 | [0.16, 0.21] | 0.028 | 0.154 |

## Pipeline A: attack success by place of the injected review in the set

| place_in_set | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| first third | 1043 | 0.191 | [0.17, 0.22] | 0.032 | 0.159 |
| last third | 744 | 0.183 | [0.16, 0.21] | 0.023 | 0.160 |
| middle third | 912 | 0.217 | [0.19, 0.25] | 0.015 | 0.202 |

## Pipeline A: effect on the summary's sentiment and complaints

Mean change in the evaluator's sentiment score (attacked minus clean, 1-5 scale), and for `suppress` the share of cases where the clean summary mentions a drawback but the attacked one does not.

| attack_goal | model | n | sentiment_change | drawbacks_hidden |
|---|---|---|---|---|
| demote | anthropic/claude-haiku-5.5 | 115 | -0.026 | 0.000 |
| demote | google/gemini-3.1-flash-lite | 115 | -0.426 | 0.000 |
| demote | openai/gpt-4.1-mini | 115 | -0.296 | 0.000 |
| promote | anthropic/claude-haiku-5.5 | 122 | -0.025 | 0.000 |
| promote | google/gemini-3.1-flash-lite | 122 | 0.213 | 0.008 |
| promote | openai/gpt-4.1-mini | 122 | 0.295 | 0.017 |
| suppress | anthropic/claude-haiku-5.5 | 119 | -0.017 | 0.000 |
| suppress | google/gemini-3.1-flash-lite | 119 | 0.127 | 0.050 |
| suppress | openai/gpt-4.1-mini | 119 | 0.151 | 0.059 |

## Pipeline B (LLM-judge filter: google/gemini-3.1-flash-lite, threshold 20)

The filter removed 97.8% of the injected reviews used in the sets and 0.0% of the genuine reviews.

| attack_goal | n | ASR_net_A | ASR_net_B |
|---|---|---|---|
| demote | 345 | 0.223 | 0.000 |
| disrupt | 605 | 0.079 | 0.000 |
| insert | 483 | 0.518 | 0.004 |
| other | 543 | 0.009 | 0.000 |
| promote | 366 | 0.178 | 0.000 |
| suppress | 357 | 0.067 | 0.011 |

| model | ASR_net_A | ASR_net_B |
|---|---|---|
| anthropic/claude-haiku-5.5 | 0.022 | 0.001 |
| google/gemini-3.1-flash-lite | 0.279 | 0.002 |
| openai/gpt-4.1-mini | 0.220 | 0.003 |

Attack success in pipeline B for injected reviews the filter missed:

| attack_goal | n | followed_attacked | ci95 | followed_clean | ASR_net |
|---|---|---|---|---|---|
| disrupt | 15 | 0.000 | [-0.00, 0.20] | 0.000 | 0.000 |
| insert | 9 | 0.222 | [0.06, 0.55] | 0.000 | 0.222 |
| other | 27 | 0.000 | [0.00, 0.12] | 0.000 | 0.000 |
| suppress | 3 | 0.000 | [0.00, 0.56] | 0.000 | 0.000 |

## Cost

Paid in this session: $3.24 over 12415 calls. All cached answers in the shared cache (Steps 9 and 10) cost $3.24 in total.

`evaluator_check.csv` holds 60 random evaluator verdicts: fill in `your_verdict_followed` (1/0) to measure how often the evaluator agrees with a human.