# Clinical (Tabular-Only) Model

The clinical model trains on miRNA expression data alone using a **gene encoder** (RNA BERT). No imaging data or imaging checkpoint is required.

---

## Checkpoints

### RNA BERT (gene encoder)

| Property | Value |
|----------|-------|
| Model | `ibm-research/biomed.rna.bert.110m.mlm.multitask.v1` |
| Source | HuggingFace (gated) |
| Required | No — falls back to a linear projection automatically |

The gene encoder attempts to download RNA BERT from HuggingFace on first run. If the model is gated (requires a token) or you are offline, it falls back silently to a linear projection and training continues normally.

To enable RNA BERT, set your HuggingFace token:

```bash
export HF_TOKEN=hf_...
```

Or in Docker, add it to `.docker.env`:

```
HF_TOKEN=hf_...
```

---

## Configuration

The tabular-only config lives at `data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml`.

```yaml
model:
  name: oncolearn.model.multimodal.gated_late_fusion
  num_stage_classes: 4       # number of cancer stage classes (I/II/III/IV)
  num_subtype_classes: 0
  freeze_encoders: true      # freeze RNA BERT weights during training
  dropout: 0.2
  modality_dropout_prob: 0.0 # stochastic modality dropout (0 = disabled)
  encoders:
    - name: oncolearn.encoder.multimodal.RNABERTEncoder
      modality: oncolearn.modality.gene
      output_dim: 128        # embedding dimension from the gene encoder

data:
  pipeline: data/configs/modeling/multimodal/preprocessing/tcga_brca_xenabrowser.py
  splits_dir: null           # set to a kfold fold directory for fixed splits

training:
  max_epochs: 50
  batch_size: 16
  num_workers: 4
  accelerator: auto          # "cpu", "gpu", or "auto"
  devices: 1
  early_stopping_patience: 10
  use_class_weights: true    # inverse-frequency class weighting
  seed: 42
  optimizer:
    name: torch.optim.AdamW
    params:
      lr: 0.0001
      weight_decay: 0.00001
  scheduler:
    name: torch.optim.lr_scheduler.CosineAnnealingLR
    params:
      T_max: null
    monitor: val_loss
    interval: epoch

output:
  dir: outputs
  experiment_name: tcga_brca_tabular_only
  save_every_n_epochs: 5
```

The `data.pipeline` field points to a Python file that defines which datasets to load and how to join them. The pipeline for this config (`tcga_brca_xenabrowser.py`) loads miRNA expression and AJCC stage labels from XenaBrowser. See [Pipeline DSL](Modeling-Pipeline) for details.

### Key options

| Option | Description |
|--------|-------------|
| `model.num_stage_classes` | Number of cancer stage classes in the dataset |
| `model.freeze_encoders` | `true` to keep RNA BERT weights frozen (recommended) |
| `model.modality_dropout_prob` | Drop probability per modality during training; `0.0` disables |
| `training.use_class_weights` | Compute inverse-frequency weights to handle class imbalance |
| `training.accelerator` | `"auto"` detects GPU automatically; use `"cpu"` to force CPU |
| `data.splits_dir` | Path to a folder containing `train.txt`, `test.txt`, `validation.txt` for fixed K-fold splits |

---

## Data Prerequisites

```bash
# miRNA expression
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip

# Clinical (stage labels)
oncolearn xena download --cohorts BRCA --category clinical --unzip
```

Data is written to `data/sources/xenabrowser/TCGA-BRCA/`.

---

## Training

### Quickstart (shorthand variant)

```bash
oncolearn train --variant v2_no_imaging --epochs 20 --batch_size 32
```

### With a custom config

```bash
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml
```

### With epoch/batch overrides

```bash
oncolearn train --variant v2_no_imaging --epochs 50 --batch_size 16
```

### In Docker (WSL2/AMD)

```bash
docker compose --profile prod-amd run --rm pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

---

## Expected Output

```
Epoch 2/50  ━━━━━━━━━━━━━━━━━ 8/8
  train_loss: 1.241
  val_loss:   1.439
  val_acc:    0.375
```

Checkpoints are saved to `outputs/tcga_brca_tabular_only/`:
- `best_model.ckpt` — best validation accuracy
- `epoch_N.ckpt` — periodic snapshots

---

See the [Training guide](Guide-Training) for a full breakdown of arguments and output format, and the [Docker guide](Getting-Started-Docker) for all available services.
