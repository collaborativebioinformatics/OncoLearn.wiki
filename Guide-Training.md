# Training Pipeline

The OncoLearn training pipeline trains a multimodal cancer classification model using genomic (miRNA/RNA), and optionally medical imaging, data.

## Overview

The trainer builds a **GatedLateFusionClassifier** from encoders specified in the experiment config:

| Encoder | Model | Input |
|---------|-------|-------|
| Gene | RNA BERT (`ibm-research/biomed.rna.bert.110m.mlm.multitask.v1`) | miRNA expression matrix |
| Image *(optional)* | FM-BCMRI 3D ViT | MRI/mammography images |

> **Note:** RNA BERT is a gated HuggingFace model. If it cannot be downloaded (no token, or offline), the gene encoder automatically falls back to a linear projection so training can proceed without pretrained weights.
>
> **Memory:** The SCBert transformer has O(n²) attention. To keep it tractable the encoder truncates its input to the top 512 features by magnitude before the forward pass (configurable via `max_seq_len` in the encoder config).

Training is driven by PyTorch Lightning with AdamW, a cosine LR scheduler, and early stopping (patience = 10 epochs).

---

## Config Files

Experiments are specified via YAML configs under `data/configs/modeling/multimodal/`:

| Config | Variant | Description |
|--------|---------|-------------|
| `tcga_brca_tabular_only.yaml` | `v2_no_imaging` | Tabular-only (miRNA + PAM50) |
| `tcga_brca_multimodal.yaml` | `v1_imaging` | Multimodal (miRNA + imaging) |

Use `--config` to pass any config directly:

```bash
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml
```

---

## Basic Usage

```bash
# Via CLI
oncolearn train --variant v2_no_imaging --epochs 10 --batch_size 8

# Or directly via the module
python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

### Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--config` | — | Path to a YAML config (takes precedence over `--variant`) |
| `--variant` | `v2_no_imaging` | Shorthand: `v1_imaging` loads `tcga_brca_multimodal.yaml`; `v2_no_imaging` loads `tcga_brca_tabular_only.yaml` |
| `--epochs` | *(from config)* | Override `training.max_epochs` (shorthand only) |
| `--batch_size` | *(from config)* | Override `training.batch_size` (shorthand only) |

---

## Variants

### `v2_no_imaging` — Tabular only

Uses only the gene/miRNA encoder. Useful when image data is unavailable or for faster iteration.

```bash
oncolearn train --variant v2_no_imaging --epochs 20 --batch_size 32
```

### `v1_imaging` — Multimodal (tabular + image)

Loads both the tabular data module and the image data module, joins them on `patient_id`, and trains the full two-encoder fusion model.

```bash
oncolearn train --variant v1_imaging --epochs 20 --batch_size 8
```

> Requires image data under `data/tcia/` and tabular data under `data/xenabrowser/`.

---

## Running in Docker

### `docker compose` (recommended)

Use the `pytorch-prod-amd-wsl` service — volumes and memory limits are pre-configured in `docker-compose.yml`:

```bash
docker compose --profile prod-amd run --rm pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

The service mounts the following directories automatically (see `docker-compose.yml`):

| Mount | Purpose |
|-------|---------|
| `data/` | Read-only input data (Xena + TCIA) |
| `src/` | Live code — changes take effect without rebuilding the image |
| `.hf-cache/` | Persists HuggingFace model downloads |
| `models/` | Saved model checkpoints |
| `outputs/` | Training logs and Lightning checkpoints |

See the [Docker guide](Guide-Docker) for all available services and build commands.

---

## Data Prerequisites

Before training, download the required data using the CLI:

```bash
# Tabular (miRNA + PAM50 labels)
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip
oncolearn xena download --cohorts BRCA --category clinical --unzip

# Imaging (optional, v1_imaging only)
oncolearn tcia download --cohorts BRCA --yes
```

Expected directory layout:

```
data/
  xenabrowser/
    TCGA-BRCA/
      TCGA-BRCA.mirna.tsv
      pam50.tsv
  tcia/
    TCGA-BRCA/
      TCIA_TCGA-BRCA_*/
        TCGA-BRCA/
```

---

## K-Fold Splits

Generate stratified K-fold patient splits before training for reproducible cross-validation:

```bash
oncolearn xena preprocess \
  --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml \
  --n_splits 5 --seed 42
```

Then add the split folder to your config:

```yaml
splits_dir: data/configs/modeling/multimodal/splits/kfold/fold_0
```

For multimodal configs, `preprocess` automatically intersects gene ∩ image ∩ clinical patient sets before stratifying.

---

## Output

The trainer writes per-epoch metrics to stdout via PyTorch Lightning and saves checkpoints to `outputs/<experiment_name>/`:

```
Epoch 2/50  ━━━━━━━━━━━━━━━━━ 8/8
  train_loss: 1.241
  val_loss:   1.439
  val_acc:    0.375
```

Checkpoints saved:
- `best_model.ckpt` — best validation accuracy
- `epoch_N.ckpt` — periodic snapshots (every `save_every_n_epochs` epochs)

Early stopping triggers when `val_acc` does not improve for `early_stopping_patience` consecutive epochs (default: 10).

---

## Advanced Config Options

| Option | Description |
|--------|-------------|
| `model.modality_dropout_prob` | Stochastically drop a modality during training (at least one is always kept) |
| `training.use_class_weights` | Inverse-frequency class weighting to handle imbalanced stages |
| `splits_dir` | Path to external `train.txt` / `test.txt` / `validation.txt` split files |
| `training.hpo` | Optuna hyperparameter optimisation config (`n_trials`, `search_space`) |
| `training.accelerator` | `"auto"` detects GPU automatically; `"cpu"` forces CPU |
