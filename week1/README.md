# Tuwaiq AI — Week 1 Labs

This repository contains my hands-on lab work and assignments from the Tuwaiq AI program. It covers NLP, neural networks, language-model prompting, fine-tuning, alignment, and retrieval. Existing notebook code, answers, metadata, execution counts, and outputs are preserved exactly as saved.

The `week1` folder name follows the original project organization. Some notebook headings refer to other course weeks. This index includes all 16 lab topics present; labs 05, 09, and 18 were not found.

| Lab | Topic | Main Concepts |
|-----|-------|---------------|
| [01](01-text-preprocessing/README.md) | Text Preprocessing | Cleaning, Arabic normalization, and tokenization; Stop words, stemming, lemmatization, and POS tagging |
| [02](02-word-embeddings/README.md) | Word Embeddings with GloVe | Sparse versus dense vectors and GloVe; Cosine similarity, analogies, and odd-word detection |
| [03](03-ann-regression/README.md) | Artificial Neural Network Regression | Train/test splitting and scaling without leakage; Keras regression networks and learning curves |
| [04](04-rnn-lstm-gru/README.md) | Sequence Order with RNN, LSTM, and GRU | Synthetic sequences and class balance; Bag-of-words, RNN, LSTM, and GRU models |
| [06](06-encoder-decoder/README.md) | Encoder and Decoder Attention | Softmax and scaled dot-product attention; Bidirectional and lower-triangular causal masks |
| [07](07-chat-model/README.md) | Chat Models and Conversation Control | Message roles, chat templates, and system prompts; Conversation history and token budgets |
| [08](08-hugging-face-model-selection/README.md) | Hugging Face Model Selection | Model size and context requirements; Model loading, prompting, and GPU memory cleanup |
| [10](10-prompting-techniques/README.md) | Prompting Techniques | Zero-shot prompts, roles, personas, and tone; One-shot and few-shot examples |
| [11](11-advanced-prompting-evaluation/README.md) | Advanced Prompting and Evaluation | Chain-of-thought and zero-shot chain-of-thought; Self-consistency and prompt chaining |
| [12](12-function-calling/README.md) | Function and Tool Calling | Tool schemas, descriptions, and response parsing; Flight and order dictionary lookups |
| [13](13-data-and-baseline/README.md) | Instruction Data and Baseline | AG News and emotion labels mapped to words; Instruction templates and message-formatted examples |
| [14](14-lora-qlora/README.md) | LoRA and QLoRA Fine-Tuning | Prompt/completion examples and consistent scoring; LoRA rank, target modules, and adapter saving |
| [15](15-alignment-rlhf/README.md) | Human Preferences and RLHF Alignment | Helpful, honest, and harmless prompts; Base versus instruction-tuned generation |
| [16](16-dpo/README.md) | Direct Preference Optimization | Local preferences and Anthropic hh-rlhf data; Conversational prompt/chosen/rejected formatting |
| [17](17-langchain/README.md) | LangChain Models, Tools, and PDF Summarization | Hugging Face wrappers and invoke/stream/batch; Templates, chains, and text/JSON parsers |
| [19](19-embeddings-vector-databases/README.md) | Embeddings and Vector Databases | Normalized BAAI/bge-small-en-v1.5 embeddings; Cosine similarity and top-k semantic search |

## Repository Structure

Each numbered lab directory contains a README and its original notebook filename. Lab 17 uses the Ruba notebook as its main version and keeps the distinct SOLVED version in `reference/`.

```text
week1/
  README.md
  01-text-preprocessing/             # README + preserved notebook
  02-word-embeddings/
  03-ann-regression/
  04-rnn-lstm-gru/
  06-encoder-decoder/
  07-chat-model/
  08-hugging-face-model-selection/
  10-prompting-techniques/
  11-advanced-prompting-evaluation/
  12-function-calling/
  13-data-and-baseline/
  14-lora-qlora/
  15-alignment-rlhf/
  16-dpo/
  17-langchain/
    reference/                      # Alternate SOLVED notebook
  19-embeddings-vector-databases/
  assignments/
    text-classification/
    prompt-engineering/
      results/                      # Preserved CSV/JSON results
  data/                             # Train/test data + baseline log
  results/                          # Preserved DPO summary
  utilities/                        # Existing import smoke test
  preferences.jsonl                 # Lab 15 preferences for Lab 16
  version_log.json                  # Later fine-tuning experiment log
```

The private `.env`, model artifact folders, local virtual environment, and original assignment ZIP remain on disk but are excluded from publication. Empty generated-output folders are not part of the published structure.

## Assignments

- [Text classification](assignments/text-classification/README.md): sarcasm detection with preprocessing, TF-IDF, Naive Bayes, and a two-layer PyTorch network.
- [Prompt engineering](assignments/prompt-engineering/README.md): baseline ticket-routing prompts compared with DSPy on a fixed evaluation set.

## Technologies

- Python, NumPy, pandas, Matplotlib, Seaborn, and scikit-learn.
- NLTK, spaCy, and Gensim for preprocessing and word-vector exploration.
- TensorFlow/Keras and PyTorch for neural-network experiments.
- Hugging Face Transformers, Datasets, and Hub.
- DSPy, PEFT, TRL, and bitsandbytes for prompt optimization and LoRA/QLoRA/DPO experiments.
- LangChain, Requests, python-dotenv, pypdf, Gradio, and ipywidgets for model workflows and interfaces.
- Sentence Transformers and ChromaDB for semantic retrieval.
- KaggleHub for the text-classification assignment dataset.

## Highlights

- English and Arabic NLP preprocessing, static embeddings, and recurrent networks.
- Attention masks, chat templates, prompting, evaluation, and function calling.
- Instruction data preparation and comparable fine-tuning baselines.
- LoRA, QLoRA, human preference judging, reward models, and DPO.
- LangChain PDF summarization implementations and measurable vector retrieval.

## Execution Notes

These notebooks are preserved records of course work rather than a tested, portable application. Execution evidence varies: Lab 08 has no saved outputs, and Lab 17 has saved errors and unexecuted later cells. Preparation did not rerun notebooks or retrain models.

Read each notebook's setup cells for dependencies and model downloads. Dependencies vary across labs; no single verified dependency lockfile has been supplied. The existing `.venv` is local only.

Several notebooks use the kernel working directory for relative paths. For the existing shared `.env`, preferences, and output paths, set the kernel working directory to `week1` in your notebook environment. Opening a notebook from its new lab directory may default the kernel to that directory. Starting Jupyter from `week1` alone does not guarantee the kernel working directory.

Labs 13 and 14, Lab 16, and the prompt-engineering assignment contain absolute Windows paths from the original workspace. They remain unchanged and point to the existing local input locations. Another machine needs matching paths or a separately adapted execution copy.

For Lab 17, create a private `week1/.env` using the variable name in [.env.example](.env.example). Supply your own Hugging Face token locally. Populated environment files are ignored; the placeholder example is allowed.

The historical DPO summary is now in `results/`, while its original export cell still writes to the current working directory. The prompt-engineering assignment's preserved results are now alongside its notebook, while its export cell still writes to the absolute `week1/data` path. Rerunning training or export cells can overwrite local data or results; use a separate execution copy to preserve this snapshot.

## Data and Saved Results

See [data inventory](data/README.md) for sizes, record counts, and the two distinct version logs. Small datasets remain eligible for Git. Assignment CSV/JSON files and the [DPO summary](results/README.md) can be reviewed without model weights.

## Publication Review

See [publication review](PUBLISHING_REVIEW.md) for cleanup items, exclusions, security findings, and validation scope. No Git repository was initialized, and nothing was staged, committed, or uploaded during preparation.
