# Training Pipeline

The OncoLearn training pipeline trains a multimodal cancer classification model using genomic (miRNA/RNA), and optionally medical imaging, data.

## Overview

The trainer builds a **GatedLateFusionClassifier** from three encoders:

| Encoder | Model | Input |
|---------|-------|-------|
| Gene | RNA BERT (`ibm-research/biomed.rna.bert.110m.mlm.multitask.v1`) | miRNA expression matrix |
| Clinical | FT-Transformer | Scalar clinical features |
| Image *(optional)* | MRMG Hierarchical Image Encoder | MRI/pathology images |

Training uses AdamW with a `ReduceLROnPlateau` scheduler and early stopping (patience = 10 epochs).

---

## Basic Usage

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

### Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--variant` | `v1_imaging` | `v1_imaging` includes the image encoder; `v2_no_imaging` uses tabular data only |
| `--epochs` | `10` | Maximum number of training epochs |
| `--batch_size` | `16` | Batch size for training and validation |

---

## Variants

### `v1_imaging` — Multimodal (tabular + image)

Loads both the tabular data module and the image data module, joins them on `patient_id`, and trains the full three-encoder fusion model.

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 20 --batch_size 8
```

> Requires image data under `data/tcia/` and tabular data under `data/xenabrowser/`.

### `v2_no_imaging` — Tabular only

Uses only the gene/miRNA and clinical encoders. Useful when image data is unavailable or for faster iteration.

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

---

## Running in Docker (WSL2)

```bash
docker run --rm \
  --shm-size=2g \
  --device /dev/dxg \
  -v "$(pwd)/data:/workspace/data:ro" \
  -v "$(pwd)/configs:/workspace/configs:ro" \
  -v "$(pwd)/models:/workspace/models" \
  -v "$(pwd)/outputs:/workspace/outputs" \
  -v "$(pwd)/src:/workspace/src" \
  -v "$(pwd)/.hf-cache:/root/.cache/huggingface" \
  -e LD_LIBRARY_PATH=/usr/lib/wsl/lib \
  -v /usr/lib/wsl:/usr/lib/wsl:ro \
  oncolearn-pytorch-prod-amd:latest \
  python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

Key mount points:

| Mount | Purpose |
|-------|---------|
| `data/` | Read-only input data (Xena + TCIA) |
| `src/` | Live code — changes take effect without rebuilding the image |
| `.hf-cache/` | Persists HuggingFace model downloads (~3 GB for RNA BERT) |
| `models/` | Saved model checkpoints |
| `outputs/` | Training logs and metrics |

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

The trainer prints per-epoch metrics to stdout:

```
Epoch 1/10
Train Loss: 1.6023, Val Loss: 1.5841
Val Stage F1: 0.2134, Val Acc: 0.3200
```

Early stopping triggers when validation F1 does not improve for 10 consecutive epochs.
