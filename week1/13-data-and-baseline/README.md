# Lab 13 — Instruction Data and Baseline

## Overview

Prepare mixed instruction data and establish a fixed baseline before fine-tuning.

## Topics Covered

- AG News and emotion labels mapped to words
- Instruction templates and message-formatted examples
- Balanced sampling and frozen splits
- Chat formatting, baseline scoring, and JSONL exports

## What I Implemented

Implemented row conversion, balanced sampling, training/prompt formatting, and normalized scoring. Exported train/test examples and an initial version log for later fine-tuning.

## Tools & Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets

## Key Learning Outcomes

- Convert rows into instruction-response examples.
- Balance tasks and classes.
- Freeze evaluation before model changes.
- Record a comparable baseline.

## Files

- [13_Data_And_Baseline_RUBA.ipynb](13_Data_And_Baseline_RUBA.ipynb) — preserved main notebook with original answers and outputs.
- [Shared data](../data/README.md) — training/test JSONL files and the initial baseline log.

## Execution Notes

The export cell uses an absolute Windows DATA_DIR pointing to the existing local week1/data folder. A different machine needs a matching path or a separately adapted execution copy.

