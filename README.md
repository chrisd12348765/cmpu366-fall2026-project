# Conversation history and dialogue acts in Portal 2

CMPU 366 research project, Christian Davidson.

Is there an effect of conversation history on untrained, prompted Qwen3.8-27B for dialog act classification of the [Portal Dialogue Corpus](https://berkeley-nlp.github.io/portal-dialogue-corpus/) (Tomlin et al. 2025)? The model labels each target utterance under three conditions:

| Condition | History shown |
| --- | --- |
| `none` | The target alone. |
| `true` | The 5 utterances that ended at or before the target started. |
| `donor` | A 5-utterance window from another pair, same course and level, within 20% of the true history's Qwen tokens. |

The reference is GPT-4o's released labels. Primary metric is macro-F1 for 12 acts. Performance on the original prompt (600 eval items, 15 player pairs) using different history settings: without history (macro-F1=0.399), with true history (macro-F1=0.475) and with donor history (macro-F1=0.383). Difference between true and donor history (+0.092) has 95% pair bootstrap confidence interval [0.059, 0.114]. Comparison with a revised prompt with better defined acts is done in notebook 05.

## Run order

Run the notebooks in order, from `code/`. Their paths are relative to it.

1. `01_eda.ipynb` explores the corpus and finds the 9 files whose labels can't be used.
2. `02_prepare_items.ipynb` builds pilot (30 items), dev (313, from the pilot pairs and including the 30 pilot items) and eval (600) from a pair split (3 pilot pairs, 15 eval pairs).
3. `03_check_labels.ipynb` is my y/n check of 100 released labels, drawn from the first 20 eval items per pair.
4. `04_baseline.ipynb` is the baseline, with the original prompt.
5. `05_prompt.ipynb` is the revised prompt and the comparison of the two prompts.

The numbers used in the paper are from 04 and 05 with `SPLIT = 'eval'`. The output of the figure cells is `paper/figures/*.pdf`. Some cells (figures, half sample replication, examples in the paper) are only for eval. The output of the experiments is stored in `data/results/`.

## Setup

```
uv venv .venv && uv pip install -r code/requirements.txt
```

This needs Python 3.13. Open the notebooks in VS Code (Jupyter extension) or JupyterLab and pick the `.venv` kernel.

Download the corpus ZIP from https://portal-dialogue-corpus.s3.amazonaws.com/public/annotated_transcripts.zip (SHA-256 `7856c791873904e4a4dc9cd558211041614f759fa1f3bae370ce28146eb30bd2`). Save it as `data/annotated_transcripts.zip` and unzip it there:

```
unzip data/annotated_transcripts.zip -d data -x "__MACOSX/*"
```

That gives `data/annotated_transcripts/`.

## Reruns and the model server

All the outputs of the models are stored in `data/runs/`. The item files (`data/pilot.jsonl`, `dev.jsonl`, `eval.jsonl`) and the Qwen token cache (`data/token-cache.json`) quote the corpus, so they are not in the repo. 02 rebuilds them from the corpus, and it needs the server once for this, because donors are matched on Qwen token counts. After that, re-running 04 on any split, or 05 on dev or eval, will not make any API call. 05 was never run on pilot. Only when there are new items or when the run files are removed will the API be called, so delete a prompt's run files after changing it.

The model used is Qwen3.8-27B (Unsloth's UD-Q4_K_M GGUF, [weights](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)) via llama.cpp (build b654-d222767) using llama-swap. The server address in the `requests.post` calls in 02, 04 and 05 is a placeholder, `http://YOUR-LLAMA-SWAP-HOST:PORT`. Replace it with your own llama-swap server, with the model named `qwen3.8-27b`. The decoding is done with greedy search (temperature 0, max 16 tokens, no thinking).

## Building the paper

```
cd paper && latexmk -pdf paper.tex
```

## Layout

| Folder | Contents |
| --- | --- |
| `paper/` | `paper.tex`, `custom.bib`, `figures/` (made by 04 and 05), the ACL style files, and `lightning/`, an earlier lightning-talk slide whose numbers predate the final 600-item results. |
| `code/` | The five notebooks and `requirements.txt`. |
| `data/` | My label check, model answers and results. The corpus, the item files and the token cache are not in the repo. |
