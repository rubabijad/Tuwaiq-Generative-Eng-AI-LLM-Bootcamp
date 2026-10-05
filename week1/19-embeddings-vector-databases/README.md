# Lab 19 — Embeddings and Vector Databases

## Overview

Measure semantic retrieval quality before connecting retrieved content to an LLM.

## Topics Covered

- Normalized BAAI/bge-small-en-v1.5 embeddings
- Cosine similarity and top-k semantic search
- Keyword retrieval baseline
- Chroma documents, IDs, metadata, and filters
- Hit rate at 1, 3, and 5

## What I Implemented

Embedded the help-centre articles and implemented semantic and keyword search with hit-rate evaluation. Added a Chroma collection, metadata-filtered queries, and database retrieval comparisons on the same labeled questions.

## Tools & Technologies

- Python
- Sentence Transformers
- ChromaDB
- NumPy
- pandas

## Key Learning Outcomes

- Compute similarity using normalized vectors.
- Compare semantic retrieval with a keyword baseline.
- Store documents alongside metadata.
- Evaluate top-k retrieval with labeled questions.

## Files

- [19_Embeddings_and_Vector_Databases_RUBA.ipynb](19_Embeddings_and_Vector_Databases_RUBA.ipynb) — preserved main notebook with original answers and outputs.
- The article corpus and labeled questions are defined inside the notebook; no external dataset file is required for these examples.

