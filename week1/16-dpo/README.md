# Lab 16 — Direct Preference Optimization

## Overview

Train on preferences and compare reward scores with human judgments before and after DPO.

## Topics Covered

- Local preferences and Anthropic hh-rlhf data
- Conversational prompt/chosen/rejected formatting
- LoRA, DPO beta, and reference-model behavior
- Implicit rewards, held-out scoring, and length bias

## What I Implemented

Implemented loaders, public-data conversion, DPO formatting, and reward scoring. Configured DPOTrainer with LoRA, compared before/after answers, added interactive judgments, and saved a summary.

## Tools & Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- PEFT
- TRL
- ipywidgets
- IPython

## Key Learning Outcomes

- Format preferences for DPO.
- Understand beta and the reference policy.
- Compare reward margins with held-out scores.
- Check human quality and length bias.

## Files

- [16_DPO_Lab_Ruba.ipynb](16_DPO_Lab_Ruba.ipynb) — preserved main notebook with original answers and outputs.
- [preferences.jsonl](../preferences.jsonl) — local human preferences.
- [dpo_results.json](../results/dpo_results.json) — preserved experiment summary.

## Execution Notes

PREF_PATH is an absolute Windows path to week1/preferences.jsonl; the input remains in place. Rerunning the export writes dpo_results.json in the kernel working directory. The historical summary is now in week1/results/. Generated dpo_out/ artifacts are ignored.

