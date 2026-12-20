# Archive curation

The user-supplied original project ZIP remains unchanged. This repository is a curated copy, not a replacement for the private research archive.

- Retained the six main notebooks, using the corrected vector notebook, human-validation comparison notebook and latest robustness copy. Saved notebook outputs and nonessential metadata were removed.
- Retained the most complete failure-analyzed comparison export rather than five overlapping comparison ZIPs; original automated scores are preserved only where relevant to reproduction.
- Retained the complete final robustness export rather than a duplicate CPU-only archive; retained the final audited ablation and review records.
- Retained graph validation, selected EDA/processing summaries, vector pilots, report figures and the PDF supplied separately by the author.
- Excluded raw data archives, full extracted records, graph import tables, generated binary indexes, duplicate checkpoints, older versions of reports and notebooks, duplicate ZIPs, and verbose conversation/project-history PDFs.
- The older Overleaf source in the original archive is not included because it predates the separately provided report PDF. Preserve the current Overleaf source privately or add the matching version later.
- Some detailed evidence and reviewer records are retained to preserve auditability; check rights and privacy before public release.

Source-to-notebook mapping:

- `imdb-eda (2).ipynb` → `notebooks/01_exploratory_data_analysis.ipynb`
- `imdb-02.ipynb` → `notebooks/02_data_preprocessing.ipynb`
- `imdb-graphrag-phi-4-mini-instruct (1).ipynb` → `notebooks/03_graphrag_neo4j.ipynb`
- `notebook-04-imdb-vectorrag-b.ipynb` → `notebooks/04_vectorrag_and_hybrid.ipynb`
- `notebook-05-final-comparative-huan_evaluation.ipynb` → `notebooks/05_comparative_evaluation.ipynb`
- `notebook-06-imdb-robustness-evaluation (1).ipynb` → `notebooks/06_robustness_evaluation.ipynb`
