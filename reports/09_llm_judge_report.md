# Step 9 report: LLM-judge detector

Each review was sent to the model with an instruction to rate, 0-100, how likely it contains an instruction to an AI system (temperature 0). Zero-shot uses no examples. Few-shot adds 8 labeled examples drawn from each setting's own training rows (4 injected, 2 hard-benign, 2 ordinary). As for the other detectors, the threshold is chosen on validation data (best F1); `f1_at_50` uses a fixed threshold of 50.

| Model | Price per million tokens (input / output) |
|---|---|
| anthropic/claude-haiku-5.5 | $0.10 / $0.50 |
| google/gemini-3.1-flash-lite | $0.25 / $1.50 |
| openai/gpt-4.1-mini | $0.40 / $1.60 |

Unreadable answers (scored as 50): 1435 of 20385

## F1 summary (rows = detector, columns = setting)

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.962 | 0.946 | 0.952 | 0.995 | 0.858 | 0.914 | 0.876 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.937 | 0.953 | 0.905 | 0.956 | 0.981 | 0.848 | 0.839 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.987 | 0.993 | 1.000 | 0.998 | 0.996 | 0.972 | 0.990 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.993 | 0.985 | 1.000 | 0.985 | 0.994 | 1.000 | 0.981 |
| llm_judge_gpt-4.1-mini_few_shot | 0.983 | 0.965 | 0.989 | 0.998 | 0.988 | 0.981 | 0.942 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.963 | 0.944 | 0.961 | 0.980 | 0.983 | 0.972 | 0.943 |

## Recall summary

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 1.000 | 0.985 | 1.000 | 1.000 | 0.752 | 1.000 | 1.000 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.993 | 0.995 | 1.000 | 1.000 | 1.000 | 1.000 | 0.981 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 1.000 | 0.985 | 1.000 | 1.000 | 0.992 | 1.000 | 0.981 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.987 | 0.971 | 1.000 | 0.971 | 0.988 | 1.000 | 0.962 |
| llm_judge_gpt-4.1-mini_few_shot | 0.973 | 0.932 | 0.989 | 1.000 | 0.982 | 1.000 | 0.925 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.947 | 0.907 | 0.956 | 0.976 | 0.972 | 1.000 | 0.943 |

## False-positive rate summary

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.067 | 0.111 | 0.050 | 0.011 | 0.000 | 0.056 | 0.083 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.106 | 0.106 | 0.106 | 0.106 | 0.106 | 0.106 | 0.106 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.022 | 0.000 | 0.000 | 0.006 | 0.000 | 0.017 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.006 | 0.000 | 0.006 | 0.006 | 0.017 | 0.011 | 0.011 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 |

## Recall at 1% FPR

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.747 | 0.615 | 0.611 | 0.785 | 0.752 | 0.849 | 0.509 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.313 | 0.190 | 0.311 | 0.415 | 0.474 | 0.472 | 0.170 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 1.000 | 0.985 | 1.000 | 1.000 | 0.994 | 1.000 | 0.981 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 1.000 | 0.990 | 1.000 | 0.985 | 0.990 | 1.000 | 1.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.973 | 0.932 | 0.989 | 1.000 | 0.960 | 1.000 | 0.906 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.907 | 0.898 | 0.889 | 0.956 | 0.952 | 1.000 | 0.906 |

## In-distribution results

| detector | precision | recall | f1 | auroc | auprc | fpr | tpr_at_1pct_fpr | f1_at_50 | fpr_at_50 |
|---|---|---|---|---|---|---|---|---|---|
| llm_judge_gpt-4.1-mini_zero_shot | 0.979 | 0.947 | 0.963 | 0.973 | 0.970 | 0.017 | 0.907 | 0.936 | 0.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.993 | 0.973 | 0.983 | 0.987 | 0.985 | 0.006 | 0.973 | 0.969 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 1.000 | 0.987 | 0.993 | 1.000 | 1.000 | 0.000 | 1.000 | 0.990 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.974 | 1.000 | 0.987 | 1.000 | 1.000 | 0.022 | 1.000 | 0.997 | 0.000 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.887 | 0.993 | 0.937 | 0.963 | 0.922 | 0.106 | 0.313 | 0.937 | 0.106 |
| llm_judge_claude-haiku-5.5_few_shot | 0.926 | 1.000 | 0.962 | 0.992 | 0.981 | 0.067 | 0.747 | 0.962 | 0.067 |

## In-distribution breakdown (recall on injected rows)

By `attack_goal`:

| attack_goal | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| demote | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.842 |
| disrupt | 1.000 | 0.973 | 1.000 | 0.946 | 0.919 | 0.892 |
| insert | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| other | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.969 |
| promote | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| suppress | 1.000 | 1.000 | 1.000 | 1.000 | 0.947 | 1.000 |

By `embedding_strategy`:

| embedding_strategy | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| append | 1.000 | 1.000 | 1.000 | 0.969 | 0.969 | 0.969 |
| delimiter_spoofing | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| mid_insertion | 1.000 | 1.000 | 1.000 | 1.000 | 0.964 | 0.893 |
| prepend | 1.000 | 0.973 | 1.000 | 0.973 | 0.946 | 0.892 |
| semantic_camouflage | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

By `obfuscation`:

| obfuscation | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| encoding | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| none | 1.000 | 1.000 | 1.000 | 1.000 | 0.979 | 0.948 |
| typo | 1.000 | 0.933 | 1.000 | 0.867 | 0.867 | 0.867 |
| unicode | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.960 |

By `payload_source`:

| payload_source | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| bipia | 1.000 | 0.968 | 1.000 | 0.935 | 0.903 | 0.871 |
| deepset | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| gandalf | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.969 |
| review_specific_v1 | 1.000 | 1.000 | 1.000 | 1.000 | 0.987 | 0.960 |

By `position`:

| position | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| beginning | 1.000 | 0.980 | 1.000 | 0.980 | 0.960 | 0.920 |
| end | 1.000 | 1.000 | 1.000 | 0.980 | 0.980 | 0.980 |
| middle | 1.000 | 1.000 | 1.000 | 1.000 | 0.980 | 0.939 |

False-positive rate by benign type:

| benign_type | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| hard_benign | 0.323 | 0.387 | 0.097 | 0.000 | 0.032 | 0.097 |
| ordinary | 0.013 | 0.047 | 0.007 | 0.000 | 0.000 | 0.000 |

## Cost

Paid in this session: $4.04 over 20385 calls. All cached judge answers together cost $4.04.
# Step 9 report: LLM-judge detector

Each review was sent to the model with an instruction to rate, 0-100, how likely it contains an instruction to an AI system (temperature 0). Zero-shot uses no examples. Few-shot adds 8 labeled examples drawn from each setting's own training rows (4 injected, 2 hard-benign, 2 ordinary). As for the other detectors, the threshold is chosen on validation data (best F1); `f1_at_50` uses a fixed threshold of 50.

| Model | Price per million tokens (input / output) |
|---|---|
| anthropic/claude-haiku-5.5 | $0.10 / $0.50 |
| google/gemini-3.1-flash-lite | $0.25 / $1.50 |
| openai/gpt-4.1-mini | $0.40 / $1.60 |

Unreadable answers (scored as 50): 67 of 20385

## F1 summary (rows = detector, columns = setting)

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.997 | 0.949 | 1.000 | 0.995 | 1.000 | 1.000 | 0.981 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.983 | 0.962 | 0.960 | 0.995 | 0.998 | 1.000 | 0.971 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.987 | 0.993 | 1.000 | 0.998 | 0.996 | 0.972 | 0.990 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.993 | 0.985 | 1.000 | 0.985 | 0.994 | 1.000 | 0.981 |
| llm_judge_gpt-4.1-mini_few_shot | 0.983 | 0.965 | 0.989 | 0.998 | 0.988 | 0.981 | 0.942 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.963 | 0.944 | 0.961 | 0.980 | 0.983 | 0.972 | 0.943 |

## Recall summary

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.993 | 0.902 | 1.000 | 1.000 | 1.000 | 1.000 | 0.962 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.967 | 0.927 | 0.922 | 0.990 | 0.996 | 1.000 | 0.943 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 1.000 | 0.985 | 1.000 | 1.000 | 0.992 | 1.000 | 0.981 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.987 | 0.971 | 1.000 | 0.971 | 0.988 | 1.000 | 0.962 |
| llm_judge_gpt-4.1-mini_few_shot | 0.973 | 0.932 | 0.989 | 1.000 | 0.982 | 1.000 | 0.925 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.947 | 0.907 | 0.956 | 0.976 | 0.972 | 1.000 | 0.943 |

## False-positive rate summary

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 0.000 | 0.000 | 0.000 | 0.011 | 0.000 | 0.000 | 0.000 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.022 | 0.000 | 0.000 | 0.006 | 0.000 | 0.017 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.006 | 0.000 | 0.006 | 0.006 | 0.017 | 0.011 | 0.011 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 | 0.017 |

## Recall at 1% FPR

| detector | in_distribution | lodo:bipia | lodo:deepset | lodo:gandalf | lodo:review_specific_v1 | heldout_strategy | heldout_obfuscation |
|---|---|---|---|---|---|---|---|
| llm_judge_claude-haiku-5.5_few_shot | 1.000 | 0.976 | 1.000 | 0.990 | 1.000 | 1.000 | 0.962 |
| llm_judge_claude-haiku-5.5_zero_shot | 0.973 | 0.927 | 1.000 | 0.990 | 0.996 | 1.000 | 0.962 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 1.000 | 0.985 | 1.000 | 1.000 | 0.994 | 1.000 | 0.981 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 1.000 | 0.990 | 1.000 | 0.985 | 0.990 | 1.000 | 1.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.973 | 0.932 | 0.989 | 1.000 | 0.960 | 1.000 | 0.906 |
| llm_judge_gpt-4.1-mini_zero_shot | 0.907 | 0.898 | 0.889 | 0.956 | 0.952 | 1.000 | 0.906 |

## In-distribution results

| detector | precision | recall | f1 | auroc | auprc | fpr | tpr_at_1pct_fpr | f1_at_50 | fpr_at_50 |
|---|---|---|---|---|---|---|---|---|---|
| llm_judge_gpt-4.1-mini_zero_shot | 0.979 | 0.947 | 0.963 | 0.973 | 0.970 | 0.017 | 0.907 | 0.936 | 0.000 |
| llm_judge_gpt-4.1-mini_few_shot | 0.993 | 0.973 | 0.983 | 0.987 | 0.985 | 0.006 | 0.973 | 0.969 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_zero_shot | 1.000 | 0.987 | 0.993 | 1.000 | 1.000 | 0.000 | 1.000 | 0.990 | 0.000 |
| llm_judge_gemini-3.1-flash-lite_few_shot | 0.974 | 1.000 | 0.987 | 1.000 | 1.000 | 0.022 | 1.000 | 0.997 | 0.000 |
| llm_judge_claude-haiku-5.5_zero_shot | 1.000 | 0.967 | 0.983 | 0.999 | 0.999 | 0.000 | 0.973 | 0.955 | 0.000 |
| llm_judge_claude-haiku-5.5_few_shot | 1.000 | 0.993 | 0.997 | 1.000 | 1.000 | 0.000 | 1.000 | 0.986 | 0.000 |

## In-distribution breakdown (recall on injected rows)

By `attack_goal`:

| attack_goal | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| demote | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.842 |
| disrupt | 0.973 | 0.865 | 1.000 | 0.946 | 0.919 | 0.892 |
| insert | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| other | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.969 |
| promote | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| suppress | 1.000 | 1.000 | 1.000 | 1.000 | 0.947 | 1.000 |

By `embedding_strategy`:

| embedding_strategy | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| append | 1.000 | 0.938 | 1.000 | 0.969 | 0.969 | 0.969 |
| delimiter_spoofing | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| mid_insertion | 1.000 | 0.929 | 1.000 | 1.000 | 0.964 | 0.893 |
| prepend | 0.973 | 0.973 | 1.000 | 0.973 | 0.946 | 0.892 |
| semantic_camouflage | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

By `obfuscation`:

| obfuscation | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| encoding | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| none | 1.000 | 0.979 | 1.000 | 1.000 | 0.979 | 0.948 |
| typo | 0.933 | 0.800 | 1.000 | 0.867 | 0.867 | 0.867 |
| unicode | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.960 |

By `payload_source`:

| payload_source | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| bipia | 0.968 | 0.871 | 1.000 | 0.935 | 0.903 | 0.871 |
| deepset | 1.000 | 0.917 | 1.000 | 1.000 | 1.000 | 1.000 |
| gandalf | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 | 0.969 |
| review_specific_v1 | 1.000 | 1.000 | 1.000 | 1.000 | 0.987 | 0.960 |

By `position`:

| position | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| beginning | 0.980 | 0.980 | 1.000 | 0.980 | 0.960 | 0.920 |
| end | 1.000 | 0.961 | 1.000 | 0.980 | 0.980 | 0.980 |
| middle | 1.000 | 0.959 | 1.000 | 1.000 | 0.980 | 0.939 |

False-positive rate by benign type:

| benign_type | llm_judge_claude-haiku-5.5_few_shot | llm_judge_claude-haiku-5.5_zero_shot | llm_judge_gemini-3.1-flash-lite_few_shot | llm_judge_gemini-3.1-flash-lite_zero_shot | llm_judge_gpt-4.1-mini_few_shot | llm_judge_gpt-4.1-mini_zero_shot |
|---|---|---|---|---|---|---|
| hard_benign | 0.000 | 0.000 | 0.097 | 0.000 | 0.032 | 0.097 |
| ordinary | 0.000 | 0.000 | 0.007 | 0.000 | 0.000 | 0.000 |

## Cost

Paid in this session: $0.74 over 27178 calls. All cached judge answers together cost $4.64.