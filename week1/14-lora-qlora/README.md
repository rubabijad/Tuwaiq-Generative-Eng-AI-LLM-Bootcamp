# Lab 14 — LoRA and QLoRA Fine-Tuning

## Overview

Compare parameter-efficient and quantized fine-tuning on the same frozen evaluation data.

## Topics Covered

- Prompt/completion examples and consistent scoring
- LoRA rank, target modules, and adapter saving
- TRL supervised fine-tuning
- NF4 4-bit loading, double quantization, and QLoRA
- Version logs and base-model comparisons

## What I Implemented

Implemented dataset loading and scoring helpers, configured LoRA, trained and saved adapters, and added a larger quantized-model comparison with QLoRA. Recorded versions and comparisons using the shared test set.

## Tools & Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- PEFT
- TRL
- bitsandbytes
- pandas

## Key Learning Outcomes

- Keep data and scoring consistent.
- Explain what LoRA adapters train.
- Prepare a quantized model for QLoRA.
- Compare fine-tuned models against untuned baselines.

## Files

- [14_LoRA_QLoRA_RUBA.ipynb](14_LoRA_QLoRA_RUBA.ipynb) — preserved main notebook with original answers and outputs.
- [Shared data](../data/README.md) — fixed train/test examples and initial baseline log.
- [Experiment log](../version_log.json) — later experiment records, separate from the baseline log.

## Execution Notes

DATA_DIR is an absolute Windows path. Relative adapter/output paths and the final version_log.json write depend on the kernel working directory. The local lora_adapter/, lora_out/, and qlora_out/ folders remain in place and are ignored.

