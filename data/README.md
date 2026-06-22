# Tutorial example data

Small example datasets used by the notebooks in [`../tutorial/`](../tutorial/). These are
**swappable stand-ins** — point the notebook paths at your own CSVs for real work.

> These files are copies of fixtures under `tests/data/` (which the test suite owns).
> They live here so the tutorials don't read from — or write generated artifacts into —
> the `tests/` tree.

| Path | What it is | Used by |
|------|-----------|---------|
| `smis_only.csv` | unlabeled SMILES (column `smiles`) | 00 (pretraining data prep, Track A) |
| `finetune/{train,val,test}.csv` | labeled molecules (`smiles` + `y_mean`) | 00, 02, 03 |
| `pretrain/train_9k/`, `pretrain/val_1k/` | ready-made sharded pretraining splits | 01 |
| `pretrain/pretrain_atom_vocab.json`, `pretrain/pretrain_bond_vocab.json` | atom/bond contextual-property vocabularies | 01 |

Notebook-generated artifacts (e.g. `smis_only.clean.csv`, `*.npz`, `smis_only_split/`)
are written back into this folder when you run the notebooks; they're safe to delete.
