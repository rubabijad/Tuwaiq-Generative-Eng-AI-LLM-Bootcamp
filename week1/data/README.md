# Shared Data

Instruction datasets support Labs [13](../13-data-and-baseline/README.md) and [14](../14-lora-qlora/README.md). Their preparation combines AG News and dair-ai/emotion with message-formatted instructions and answer labels.

| File | Size (bytes) | Contents |
|---|---:|---|
| [train.jsonl](train.jsonl) | 578,610 | 1,500 examples with task and messages fields |
| [test.jsonl](test.jsonl) | 77,763 | 200 frozen evaluation examples |
| [version_log.json](version_log.json) | 221 | One initial baseline record |
| [../preferences.jsonl](../preferences.jsonl) | 12,536 | 12 prompt/chosen/rejected pairs shared by Labs 15–16 |
| [../version_log.json](../version_log.json) | 1,127 | Seven later experiment records; distinct from the baseline log |

All listed files are suitable in size for ordinary Git storage. No dataset ignore pattern was added.

## Assignment Results

The four extracted prompt-engineering results now live [alongside their assignment](../assignments/prompt-engineering/README.md#files). The original `data_assigment.zip` is retained locally but ignored because every archived result matches its extracted counterpart byte-for-byte.

## Paths and Regeneration

Shared data and root-level preference/version files remain at their original local paths. Some notebook load/export cells retain absolute Windows paths. Read the [execution notes](../README.md#execution-notes) before running elsewhere or regenerating data.

The sarcasm assignment downloads its dataset with KaggleHub; that dataset is not bundled. Lab 19 defines its articles and labeled questions inside its notebook.
