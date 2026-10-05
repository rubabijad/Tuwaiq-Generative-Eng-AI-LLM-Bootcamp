# Publication Review

Prepared on 2026-10-05 after approval of the structure. No files were deleted and no Git operations were performed.

## Preservation and Organization

- All 19 original notebooks remain: 16 main labs, two assignments, and the alternate Lab 17 reference.
- Original filenames, code, markdown, answers, metadata, execution counts, and outputs are preserved.
- No byte-identical notebook duplicates or explicit STUDENT filenames were found.
- Lab 17's Ruba notebook is the main version; the distinct SOLVED version remains separate.
- Lab 08 has no saved execution counts or outputs. Lab 17 has saved errors and unexecuted later cells.
- Labs 05, 09, and 18 were absent.

## Retained Cleanup Items

| File / Folder | Finding | Publication treatment | Removal decision |
|---|---|---|---|
| Lab 17 reference | Distinct implementation and outputs | Included as reference | Keep |
| Assignment ZIP | Exact duplicate of four extracted results | Ignored, retained locally | No deletion authorized |
| Two version logs | Different contents and purposes | Both included | Keep |
| lora_adapter/ | Weights, config, generated model card | Ignored, retained locally | Keep local |
| dpo_out/, lora_out/, qlora_out/ | Empty at inspection | Ignored, retained locally | Keep local |
| .venv/ | Dependencies and apparent installation remnants | Entire environment ignored | No cleanup performed |
| test1.py | Library import check | Included under utilities | Keep |

## Security Findings

The private `week1/.env` contains a nonempty Hugging Face token. Its contents are never reproduced in documentation. Its value was not found in the inspected notebook sources/outputs or other project text files. Project scans identified no confirmed OpenAI key, GitHub token, AWS access key, or private key. Credential-related code and exception messages in Lab 17 were reviewed without displaying credential values.

The scan covers project text files and notebook content. It is not a guarantee against every secret format; third-party `.venv` packages are excluded wholesale. No local `.git` existed, so there was no local Git history to scan. Rotate any previously exposed credential before publishing, and repeat scanning before future staging or upload.

`.env` and `.env.*` are ignored. `.env.example` contains a placeholder and is allowed. Ignore rules do not remove already tracked files; tracking status must be checked if Git is introduced later.

## Large Files

The only project file above 10 MB is `lora_adapter/adapter_model.safetensors`: 35,237,104 bytes (33.60 MiB), excluded with its artifact folder. No project file outside `.venv` exceeds 50 MB or approaches 100 MB. Each notebook is below 1 MB.

The inspected workspace was approximately 12.87 GB, dominated by the roughly 12.84 GB local environment. Its 88 dependency files above 10 MB include files above 50 MB and 100 MB; they are all excluded through `.venv/`.

Ordinary Git storage is appropriate for the retained notebooks, datasets, and JSON/CSV summaries. If distributing weights becomes a requirement, use Git LFS or document an external download. GitHub warns above 50 MiB and blocks ordinary Git files above 100 MiB. [GitHub documentation](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)

## Validation Scope

Checks cover byte-for-byte preservation of every original project file at its retained or mapped destination, notebook JSON parsing, all lab README sections, local Markdown links, placeholder-only environment examples, project secret patterns, sizes, and intended ignore behavior.

Validation completed successfully:

- SHA-256 comparison confirmed all 35 original project files unchanged, including all 19 notebooks.
- All 19 notebooks parse as notebook format 4 JSON.
- All 16 lab READMEs contain the six requested sections.
- All 75 local documentation links and referenced Markdown anchors resolve.
- All 28 cases for the simple ignore patterns used here passed; notebooks and datasets remain eligible.
- The final scan of 55 eligible project documents/data files and notebook sources/outputs found no private environment value or recognized secret-token pattern.
- The only project file above 10 MB is the excluded adapter weight file.
- No local Git directory was created.

Notebook execution and training were not performed: they would change saved results and depend on hardware, models, services, and original paths. Read the [execution notes](README.md#execution-notes) for preserved path assumptions.

Approval for organization did not trigger staging, committing, uploading, repository creation, or deletion.
