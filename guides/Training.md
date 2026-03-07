# Training Pipeline

The OncoLearn training pipeline trains a multimodal cancer classification model using genomic (miRNA/RNA), and optionally medical imaging, data.

## Overview

The trainer builds a **GatedLateFusionClassifier** from encoders specified in the experiment config:

| Encoder | Model | Input |
|---------|-------|-------|
| Gene | RNA BERT (`ibm/biomed.rna.bert.110m.mlm.multitask.v1`) | miRNA expression matrix |
| Image *(optional)* | MRMG Hierarchical Image Encoder | MRI/pathology images |

> **Note:** RNA BERT is a gated HuggingFace model. If it cannot be downloaded (no token, or offline), the gene encoder automatically falls back to a linear projection so training can proceed without pre-trained weights.
>
> **Memory:** The SCBert transformer has O(n²) attention. To keep it tractable the encoder truncates its input to the top 512 features by magnitude before the forward pass (configurable via `max_seq_len` in the encoder config). On WSL2 with the default `mem_limit: 14g` Docker cap, 3 epochs over TCGA-BRCA completes in ~1 min/epoch on CPU.

Training is driven by PyTorch Lightning with AdamW, a cosine LR scheduler, and early stopping (patience = 10 epochs).

---

## Config Files

Experiments are specified via YAML configs under `data/configs/`:

| Config | Description |
|--------|-------------|
| `data/configs/tcga_brca_tabular_only.yaml` | Tabular-only (miRNA + PAM50) |
| `data/configs/tcga_brca_multimodal.yaml` | Multimodal (miRNA + imaging) |

Use `--config` to pass any config directly:

```bash
python -m oncolearn.trainer --config data/configs/tcga_brca_tabular_only.yaml
```

---

## Basic Usage

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

### Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--config` | — | Path to a YAML config (takes precedence over `--variant`) |
| `--variant` | `v2_no_imaging` | Shorthand: `v1_imaging` loads `tcga_brca_multimodal.yaml`; `v2_no_imaging` loads `tcga_brca_tabular_only.yaml` |
| `--epochs` | *(from config)* | Override `training.max_epochs` |
| `--batch_size` | *(from config)* | Override `training.batch_size` |

---

## Variants

### `v2_no_imaging` — Tabular only

Uses only the gene/miRNA encoder. Useful when image data is unavailable or for faster iteration.

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

### `v1_imaging` — Multimodal (tabular + image)

Loads both the tabular data module and the image data module, joins them on `patient_id`, and trains the full two-encoder fusion model.

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 20 --batch_size 8
```

> Requires image data under `data/tcia/` and tabular data under `data/xenabrowser/`.

---

## Running in Docker (WSL2)

### `docker compose` (recommended)

Use the `pytorch-prod-amd-wsl` service — volumes and memory limits are pre-configured in `docker-compose.yml`:

```bash
docker compose --profile prod-amd run --rm -it pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

The service mounts the following directories automatically (see `docker-compose.yml`):

| Mount | Purpose |
|-------|---------|
| `data/` | Read-only input data (Xena + TCIA) |
| `configs/` | Read-only experiment configs |
| `src/` | Live code — changes take effect without rebuilding the image |
| `.hf-cache/` | Persists HuggingFace model downloads |
| `models/` | Saved model checkpoints |
| `outputs/` | Training logs and Lightning checkpoints |

### `docker run` (manual)

If you need to run outside of Compose, you must pass all mounts and limits explicitly:

```bash
docker run --rm -it \
  --memory 20g \
  --memory-swap 10g \
  --device /dev/dxg \
  -e LD_LIBRARY_PATH=/usr/lib/wsl/lib \
  -v "$(pwd)/data:/workspace/data:ro" \
  -v "$(pwd)/configs:/workspace/configs:ro" \
  -v "$(pwd)/models:/workspace/models" \
  -v "$(pwd)/outputs:/workspace/outputs" \
  -v "$(pwd)/.hf-cache:/root/.cache/huggingface" \
  -v "$(pwd)/src:/workspace/src" \
  -v /usr/lib/wsl:/usr/lib/wsl:ro \
  oncolearn-pytorch-prod-amd-wsl:latest \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

> **Note:** ROCm does not work on WSL2. Training automatically falls back to CPU.

---

## Data Prerequisites

Before training, download the required data using the CLI:

```bash
# Tabular (miRNA + PAM50 labels)
oncolearn download --xena --cohorts BRCA --category mirna_seq --unzip --output ./data/xenabrowser
oncolearn download --xena --cohorts BRCA --category clinical --unzip --output ./data/xenabrowser

# Imaging (optional, v1_imaging only)
oncolearn download --tcia --cohorts BRCA --yes --output ./data/tcia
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
      ...
```

---

## Output

The trainer writes per-epoch metrics to stdout via PyTorch Lightning and saves checkpoints to `outputs/<experiment_name>/`:

```
Epoch 2/2  ━━━━━━━━━━━━━━━━━ 8/8
  train_loss: 1.241
  val_loss:   1.439
  val_acc:    0.375
```

Checkpoints saved:
- `best_model.ckpt` — best validation accuracy
- `epoch_N.ckpt` — periodic snapshots (every `save_every_n_epochs` epochs)

Early stopping triggers when `val_acc` does not improve for `early_stopping_patience` consecutive epochs (default: 10).
