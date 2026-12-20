# Saved experimental results

| Folder | Contents |
|---|---|
| eda | Summary statistics, quality checks and selected EDA charts |
| preprocessing | Original frozen sample manifest, graph relationship counts and missing-value report |
| graphrag | Corrected graph summary, node/edge counts and retrieval smoke tests |
| vectorrag | Corrected vector summary and pilot comparisons |
| comparative | Latest failure-analyzed benchmark output; original retrieval/generation records; human validation; metric and fairness audits |
| robustness | Full supplementary evaluation, including targeted hybrid review |
| ablation | Final reviewed ten-question generator ablation and underlying review records |

Use [metric_audit/audited_overall_metrics.csv](comparative/metric_audit/audited_overall_metrics.csv) and [category results](comparative/metric_audit/audited_metrics_by_question_type.csv) for the report's accuracy values. Files `overall_metrics.csv` and `metrics_by_question_type.csv` contain original judge outputs retained to support the restoration notebook; they are **not** the final audited values. For generator ablation, use [Step8_Final_Audited_Ablation_Summary.csv](ablation/Step8_Final_Audited_Ablation_Summary.csv).

The detailed result and label files are the original saved evidence, not new runs. They may include excerpts of source material and reviewer information; review them before public redistribution. Full raw corpus and duplicate intermediate archives are excluded.
