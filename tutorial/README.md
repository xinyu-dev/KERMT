# KERMT tutorials

End-to-end, runnable templates for the three KERMT workflows, plus the data
prep that feeds them. KERMT is an enhanced reimplementation of **GROVER**
(graph-transformer molecular pretraining) — these notebooks show how to take
**your own molecules** through the full pipeline.

## Notebooks (run in order)

| # | Notebook | What it covers |
|---|----------|----------------|
| 00 | [`00_data_preparation.ipynb`](00_data_preparation.ipynb) | **Start here.** CSV formats, cleaning/canonicalizing SMILES, and the two data-prep tracks (pretraining vs finetuning). |
| 01 | [`01_pretraining.ipynb`](01_pretraining.ipynb) | Pretrain a GROVER encoder from scratch (or continue-pretrain) on an unlabeled SMILES corpus. |
| 02 | [`02_finetuning.ipynb`](02_finetuning.ipynb) | Finetune a pretrained checkpoint on **your labeled** property data. |
| 03 | [`03_inference.ipynb`](03_inference.ipynb) | Predict properties for new molecules with a finetuned model. |
| 04 | [`04_features_csv_vs_cached.ipynb`](04_features_csv_vs_cached.ipynb) | *(appendix)* The two ways to supply descriptor features — on-the-fly from CSV vs pre-cached `.npz` — on a dummy dataset. |

## Prerequisites

1. **Conda env** — build it once from the repo root and use it as the notebook kernel:
   ```bash
   conda env create -n kermt -f environment.yml   # or mamba env create ...
   conda activate kermt
   ```
2. **GPU** — Volta or newer. Finetuning/prediction need ≥ 8 GB VRAM; pretraining ≥ 16 GB (≥ 32 GB recommended).
3. **Env vars** (the setup cell in each notebook sets these for you):
   ```bash
   export PYTHONPATH=$PWD
   export CUBLAS_WORKSPACE_CONFIG=:4096:8   # deterministic results
   ```
4. **Pretrained checkpoint** (for notebooks 02–03) — download `grover_base.pt`
   (or `grover_large.pt`) from the links in the [main README](../README.md#pretained-model-download)
   and place it at `reference_pretrained_models/grover_base.pt`.

## Plug in your own data

Every notebook uses the small fixtures in `data/` **only as a stand-in**.
Wherever you see a `data/...` path, swap in your own CSV. The format rules
are in notebook 00 — that's the most important one to read.

## Data format cheat-sheet

| Workflow | Input CSV | Required columns |
|----------|-----------|------------------|
| Pretraining | unlabeled molecules | `smiles` |
| Finetuning | labeled molecules (train/val/test) | `smiles` + one or more label columns |
| Prediction | target molecules | `smiles` |

> ⚠️ The column **must** be named `smiles`. Label column names are free-form;
> you tell the model the task type with `--dataset_type {regression,classification}`.
> Multiple label columns ⇒ multitask training.

## Base vs large (`grover_base` vs `grover_large`)

Same architecture family — `grover_large` is just **bigger** (wider/deeper, more
parameters → often stronger, but more VRAM and slower). Every notebook shows
**both** explicitly. How "base vs large" works per workflow:

| Workflow | How you pick the size |
|----------|------------------------|
| **Pretraining** | You set the size via `--hidden_size` / `--depth` / `--num_attn_head` (you're building a fresh model). |
| **Finetuning / Inference** | You just point `--checkpoint_path` at `grover_base.pt` or `grover_large.pt` — **the encoder dims load from the checkpoint** (`load_checkpoint` overrides the size args from the ckpt's saved `args`). No dim flags to change. |

> 🪤 **Naming gotcha:** `grover_base` is also a *checkpoint type* (vs `cmim` / `hybrid`).
> `check_checkpoint.py` reports `model_type: grover_base` for **both** the base and
> large downloads — the *type* is the pretraining objective, not the size. The size
> is in the reported `hidden_size` / `depth` / `num_attn_head`.
