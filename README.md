# Week 3 – ML and AI Assessment

## Project Overview

This repository contains four tasks covering data analysis, machine learning, semantic search, LLM experiments, and AI decision-making.

## Task 1 – Data Audit and Model Evaluation

- Audited and cleaned the support ticket dataset.
- Original records: 46; cleaned records: 38.
- Compared a baseline model with TF-IDF and Logistic Regression.
- Baseline accuracy: 0.38; Macro F1: 0.18.
- Logistic Regression accuracy: 0.75; Macro F1: 0.72.
- Used K-Means clustering to explore ticket groups.

**Decision:** TF-IDF with Logistic Regression performed better than the baseline model.

## Task 2 – Embeddings and Semantic Search

- Created a dataset containing 12 FAQs.
- Generated embeddings using Sentence Transformers.
- Implemented cosine similarity, semantic search, and keyword search.
- Compared both search methods using test queries.

**Decision:** Semantic search performed better for queries with different wording but similar meaning.

## Task 3 – Tokens, Cost and LLM Behaviour

- Counted words and tokens using tiktoken.
- Compared token counts for different types of text.
- Estimated monthly API usage and cost.
- Compared temperature 0 and 1.0 responses.
- Tested a made-up fact with and without the instruction to say "I don't know" when unsure.

**Decision:** Temperature affects response variation. Clear instructions can encourage the model to avoid unsupported answers.

## Task 4 – Decision Framework and Technical Proposal

- Evaluated five use cases: GST Calculation, Employee Leave Balance, Resume Ranking, Contract Q&A, and Sales Forecast.
- Identified suitable tools, constraints, and human review requirements.
- Prepared a technical proposal for a 60-page Contract Q&A system using RAG.

**Decision:** RAG is suitable for retrieving contract-specific information and generating answers with page references. Human review is required for important legal decisions.

## Project Files

- `task1.ipynb` – Data audit and model evaluation.
- `task2.ipynb` – Embeddings and semantic search.
- `task3.ipynb` – Token counting, cost estimation, and LLM experiments.
- `task4.ipynb` – Decision framework and technical proposal.
- `tickets_raw.csv` – Original support ticket dataset.
- `tickets_clean.csv` – Cleaned support ticket dataset.

## Conclusion

These tasks demonstrate data cleaning, machine learning evaluation, semantic search, LLM behaviour testing, and practical AI solution selection.