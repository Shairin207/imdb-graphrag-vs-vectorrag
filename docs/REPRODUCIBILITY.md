# Reproduction guide

## Environment

The notebooks target Kaggle, use `/kaggle/input` and `/kaggle/working`, and originally installed Transformers 5.20.2 along with the libraries listed in [requirements-kaggle.txt](../requirements-kaggle.txt). Saved outputs identified Tesla T4 GPUs for graph, vector and comparison notebooks. Package and hardware details are not a tested lockfile. Use the installation cells of each notebook, enable internet, and grant the notebook access to the three Neo4j secrets. Do not store actual passwords in code. EDA RAR extraction may also require an unrar-compatible system executable.

## Input / output sequence

| Stage | Attach to Kaggle | Expected output |
|---|---|---|
| 01 EDA | Original IMDb XML collection or Complete dataset.rar | IMDB_Simple_EDA_Results.zip |
| 02 Preprocessing | Stage 01 EDA export | IMDB_Preprocessing_Results.zip |
| 03 GraphRAG | Stage 02 export; dedicated Neo4j Aura database | IMDB_GraphRAG_Corrected_Results.zip |
| 04 VectorRAG | Stage 02 export | IMDB_VectorRAG_Corrected_Results.zip |
| 05 Comparison | Stage 02, 03 and **corrected** stage 04 export, Neo4j secrets, manual labels when reviewing | IMDB_Final_Comparison_Results.zip |
| 06 Robustness | Stage 02, 03 and 04 corrected exports; original comparison results with benchmark.json, all_results.jsonl, retrieval_results.jsonl, comparison_summary.json; Neo4j secrets | IMDB_Robustness_CPU_Results.zip and optional IMDB_Robustness_Full_Results.zip |

In the original project archive the corrected stage 04 bundle is named `IMDB_VectorRAG-b_Corrected_Results.zip`, but its notebook writes `IMDB_VectorRAG_Corrected_Results.zip`. Bundle discovery is content-based; avoid attaching corrected and earlier versions simultaneously.

For faithful reproduction of the original results, use the original privately retained input artifacts. Stage 05 section 17 is a separate CPU-only restoration of saved outputs and manual labels; update its hardcoded BASE to the mounted Kaggle dataset directory containing `IMDB_Final_Comparison_Results/` and `manual_judge_labels.csv`. The required original saved files are present in `results/comparative/`; copy that folder under the expected name when creating the private Kaggle input and place the manual labels next to it. Section 17 checks that answers and evidence match the original review. Do not apply old labels to newly generated answers unless matched and reviewed. Stage 06 defaults to RUN_GPU=False; use the optional GPU stage for six targeted hybrid answers with RUN_GPU=True.

## Caveats

- The original saved notebook sources end at human validation; later fairness, metric and detailed failure audit exports and final ablation review are supplied as results, but their complete standalone execution code is not present as a separate final notebook. Keep the original project documentation privately.
- There is no independent end-to-end run of the cleaned repository.
- Verify dataset provenance/license, publication approval, full runtime and database settings, and public notebook URLs.
- A clean GitHub upload does not itself resolve assignment requirements.
