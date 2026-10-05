# Lab 17 — LangChain Models, Tools, and PDF Summarization

## Overview

Build LangChain workflows from messages and chains to tools and a PDF interface.

## Topics Covered

- Hugging Face wrappers and invoke/stream/batch
- Templates, chains, and text/JSON parsers
- Tool definitions, binding, and execution
- PDF documents, chunks, and map-reduce summaries
- Gradio and environment-variable loading

## What I Implemented

Implemented model wrappers, chains, weather/calculator tools, and an execution loop. Added PDF loading, chunking, summarization, and a Gradio handler. The main notebook has partial execution evidence and an authentication assertion error; later PDF/app cells are unexecuted. The distinct SOLVED reference is retained with its saved errors.

## Tools & Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Hub
- LangChain
- Requests
- python-dotenv
- pypdf
- Gradio

## Key Learning Outcomes

- Compose prompts, models, and parsers.
- Use messages across invocation modes.
- Execute tool requests and return results.
- Structure summaries around chunks and metadata.

## Files

- [17_LangChain_Lab_Ruba.ipynb](17_LangChain_Lab_Ruba.ipynb) — preserved main notebook with original answers and outputs.
- [Alternate SOLVED notebook](reference/17_LangChain_Lab_SOLVED_EXACT_VSCODE.ipynb) — distinct reference implementation; no content was merged.

## Execution Notes

The main notebook reads .env from Path.cwd(). Use week1 as the kernel working directory for the existing private week1/.env. See the [execution notes](../README.md#execution-notes). PDF inputs are supplied at runtime; no PDF dataset is bundled.

