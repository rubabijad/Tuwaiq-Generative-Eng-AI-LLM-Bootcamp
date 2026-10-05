# Lab 15 — Human Preferences and RLHF Alignment

## Overview

Explore human feedback and reward-model alignment through paired model answers.

## Topics Covered

- Helpful, honest, and harmless prompts
- Base versus instruction-tuned generation
- Blind judging and reward-model agreement
- Reward-hacking tests and preference exports

## What I Implemented

Implemented base/chat prompting, generated answer pairs, and added interactive blind judging. Scored answers, compared human and model judgments, tested misleading answer changes, and exported preferences. The lab explores RLHF concepts; it does not implement PPO training.

## Tools & Technologies

- Python
- PyTorch
- Hugging Face Transformers
- ipywidgets
- IPython

## Key Learning Outcomes

- Collect preferences without answer provenance.
- Compare human judgments with reward scores.
- Recognize reward-model limitations.
- Prepare chosen/rejected examples.

## Files

- [15_Alignment_RLHF_Lab_RUBA.ipynb](15_Alignment_RLHF_Lab_RUBA.ipynb) — preserved main notebook with original answers and outputs.
- [preferences.jsonl](../preferences.jsonl) — 12 saved pairs shared with Lab 16.

