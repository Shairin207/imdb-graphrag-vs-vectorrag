# IMDb GraphRAG vs. VectorRAG

A comparative study of graph-based and dense-vector retrieval-augmented generation on a shared IMDb movie corpus.

![Research](https://img.shields.io/badge/Project-Research-2563eb) ![Python](https://img.shields.io/badge/Python-Notebooks-3776AB) ![Neo4j](https://img.shields.io/badge/Neo4j-GraphRAG-078b8a) ![FAISS](https://img.shields.io/badge/FAISS-VectorRAG-f59e0b)

**Author:** Shairin Akter Hashi • AIML506 • East West University

[Research report](report/IMDb_GraphRAG_Report.pdf) · [Reproduction guide](docs/REPRODUCIBILITY.md) · [Evaluation artifacts](results/README.md) · [Dataset source](data/README.md)

## Overview

The project compares structured graph retrieval using Neo4j and parameterized Cypher with semantic vector retrieval using BGE embeddings and FAISS. Both pipelines use the same frozen 2,000-movie corpus and primary language model, Phi-4-mini-instruct. Additional experiments examine lexical–dense hybrid retrieval, paraphrase robustness, failure modes, human–LLM judge agreement and generator ablation.

<p align="center">
  <img src="assets/fig01_framework.png" alt="Overall GraphRAG and VectorRAG comparative framework" width="630">
</p>

## Findings

| Metric | GraphRAG | VectorRAG |
|---|---:|---:|
| Hit@5 | 100.00% | 66.67% |
| Recall@5 | 100.00% | 66.67% |
| Precision@5 | 21.67% | 13.33% |
| MRR@5 | 100.00% | 55.56% |
| nDCG@5 | 100.00% | 58.30% |
| Audited strict answer accuracy | 90.00% | 43.33% |
| Median retrieval latency | 1.279 s | 0.010 s |
| Median generation latency | 2.130 s | 4.349 s |
| Median context size (tokens) | 831.5 | 2,235.5 |

Source: [audited overall metrics](results/comparative/metric_audit/audited_overall_metrics.csv). Retrieval metrics cover 24 answerable questions; strict accuracy covers all 30 questions (27/30 vs. 13/30). Latency measurements are descriptive, not a hardware-controlled benchmark.

<p align="center">
  <img src="assets/fig06_retrieval.png" alt="Retrieval metrics" width="650">
</p>

On six paraphrased questions, Hit@5 was 33.33% for GraphRAG, 83.33% for dense VectorRAG and 100% for the lexical–dense hybrid. All three retrieved the gold evidence on six new question targets already present in the corpus. The hybrid is **not** graph–vector fusion; its generation experiment covers six selected dense failures rather than the full benchmark.

## Architecture and methods

| GraphRAG | VectorRAG |
|---|---|
| Entity linking and question-type matching | BGE-small-en-v1.5 text embeddings |
| Neo4j: 46,478 nodes, 77,151 relationships | FAISS: 2,628 chunks, 384-dimensional vectors |
| Parameterized Cypher, graph traversal and aggregation | Dense similarity ranking; optional TF-IDF + reciprocal rank fusion |
| Retrieve movie records and computed evidence | Retrieve top-five unique movie records |

<p align="center">
  <img src="assets/fig04_graphrag.png" alt="GraphRAG retrieval pipeline" width="42%">
  <img src="assets/fig05_vectorrag.png" alt="VectorRAG retrieval pipeline" width="42%">
</p>

### Models

- **Embedding:** BAAI/bge-small-en-v1.5
- **Primary generator:** microsoft/Phi-4-mini-instruct
- **Ablation generator:** Qwen/Qwen2.5-1.5B-Instruct
- **Automated judge:** Qwen/Qwen2.5-7B-Instruct

## Repository structure

| Directory | Contents |
|---|---|
| [notebooks/](notebooks/README.md) | Six corrected Kaggle notebooks in execution order |
| [results/](results/README.md) | EDA summaries, graph checks, final comparison, audit evidence, robustness and ablation |
| [assets/](assets/README.md) | Methodology diagrams and publication charts |
| [report/](report/IMDb_GraphRAG_Report.pdf) | Supplied final report PDF |
| [data/](data/README.md) | Dataset attribution and input preparation |
| [docs/](docs/REPRODUCIBILITY.md) | Reproduction, file selection and GitHub upload guide |

## Running the study

The original experiments are Kaggle notebooks, not a standalone desktop application. Enable internet and configure GPU resources for model inference. Create the Neo4j Kaggle secrets `NEO4J_URI`, `NEO4J_USERNAME` and `NEO4J_PASSWORD` before running graph modules. Use a dedicated research database; graph import replaces existing relationships for the selected corpus.

Download the source dataset separately, then execute notebooks 01–06 in order, attaching each required prior output as a Kaggle input. Notebook 05 includes a separate saved-result restoration stage; notebook 06 includes an optional GPU stage. See [the detailed guide](docs/REPRODUCIBILITY.md). Do not attempt to install Kaggle-specific secrets packages on a normal Windows terminal.

## Limitations and reproducibility

The benchmark contains only 30 questions and ten distinct gold movies. The entity templates align with some benchmark questions; semantic gold sets are not exhaustive. Human review is limited and some answer/evidence pairs were audited. Corrected metrics, rather than original automated-judge metrics, are used above. Exact dataset archive version, full hardware configuration, clean notebook execution and final audit-code availability remain to be confirmed. The notebooks have been organized and their saved outputs cleared; this package has not been run end to end.

## Dataset and rights

The report cites Renato Montaleão Brum Alves, *Information Retrieval Dataset – Internet Movie Database (IMDB)*, Mendeley Data, version 2, DOI: [10.17632/rth2kr5hxf.2](https://doi.org/10.17632/rth2kr5hxf.2). The report identifies CC BY 4.0 as the repository licence; verify the exact local archive and redistribution rights independently. Raw datasets, extracted full corpora and FAISS indexes are not tracked. Some saved evaluation records contain evidence excerpts and reviewer annotations, and the report contains the author's student ID. Keep this repository private until rights, personal information and institutional publication requirements have been reviewed.

No software license has been selected on behalf of the project author. See the [report](report/IMDb_GraphRAG_Report.pdf) for complete citations.
