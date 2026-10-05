# Assignment — Prompt Engineering and DSPy Evaluation

## Overview

Compare a baseline prompt with a DSPy-optimized ticket-routing predictor using the same frozen test set and scoring rules.

## Topics Covered

- Seven routing labels, including clarification and refusal cases.
- Label extraction, accuracy, invalid-output rate, and elapsed time.
- Local Hugging Face model wrapper and plain-label DSPy adapter.
- BootstrapFewShot optimization and per-example improvements/regressions.

## What I Implemented

Implemented prompting helpers and an evaluator, then a local DSPy wrapper, output adapter, routing signature, and metric. Evaluated baseline and optimized predictions on the same cases and exported CSV/JSON comparisons.

## Tools & Technologies

Python, PyTorch, Hugging Face Transformers, DSPy, and pandas. The saved assignment uses Qwen/Qwen2.5-1.5B-Instruct.

## Key Learning Outcomes

- Freeze evaluation before optimizing.
- Measure correct predictions separately from valid outputs.
- Connect a local model to DSPy.
- Compare accuracy gains with latency and regressions.

## Files

- [Assignment notebook](Prompt_Engineering_Assignment_RUBA.ipynb) — preserved implementation and outputs.
- [baseline_results.csv](results/baseline_results.csv) — baseline predictions and correctness.
- [dspy_results.csv](results/dspy_results.csv) — optimized predictions and correctness.
- [comparison.csv](results/comparison.csv) — aggregate method comparison.
- [assignment_results.json](results/assignment_results.json) — model, scores, timings, and changed predictions.

## Execution Notes

The four saved result files were moved from `week1/data/data_assigment/` into this assignment's `results/` folder. The unchanged export cell uses an absolute Windows path to `week1/data` and writes new results there when rerun. The original ZIP stays local, is ignored, and exactly duplicates these results.
