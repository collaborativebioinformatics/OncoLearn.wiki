# Multimodal Model

The multimodal model trains on **miRNA expression + MRI/mammography imaging** using a gene encoder (RNA BERT) and a hierarchical image encoder (FM-BCMRI). Both modalities are fused via a gated late-fusion module.

> This variant requires imaging data downloaded via TCIA and a pretrained FM-BCMRI checkpoint. Patient overlap between tabular and imaging datasets is small (inner join on `patient_id`).

---

## Checkpoints

### RNA BERT (gene encoder)

| Property | Value |
|----------|-------|
| Model | `ibm-research/biomed.rna.bert.110m.mlm.multitask.v1` |
| Source | HuggingFace (gated) |
| Required | No — falls back to a linear projection automatically |

Set `HF_TOKEN` in your environment or in `.docker.env` to enable RNA BERT. If unavailable, training continues with a linear projection in place of the transformer.

### FM-BCMRI (image encoder)

| Property | Value |
|----------|-------|
| Model | FM-BCMRI pretrained checkpoint |
| Source | [Google Drive (FM-BCMRI project)](https://drive.google.com/drive/folders/1hQiwAwHooyc83x7eCl8PKtYfL-MWH5yd?usp=drive_link) |
| Required | No — falls back to a pretrained ResNet-50 (ImageNet) automatically |
| Default path | `/workspace/models/breast_MR_checkpoint.pth.tar` |

Download `breast_MR_checkpoint.pth.tar` from the link above and place it in the `models/` directory:

```
OncoLearn/
└── models/
    └── breast_MR_checkpoint.pth.tar
```

If the checkpoint is missing or the path is wrong, the image encoder automatically falls back to a ResNet-50 backbone with a warning logged.

---

## Configuration

The multimodal config lives at `data/configs/tcga_brca_multimodal.yaml`.

```yaml
model:
  name: gated_late_fusion
  num_stage_classes: 5       # number of cancer stage classes
  num_subtype_classes: 0     # set > 0 to add a subtype classification head
  freeze_encoders: true      # freeze pretrained encoder weights during training
  dropout: 0.2
  modality_dropout_prob: 0.0 # stochastic modality dropout (0 = disabled)
  encoders:
    - name: gene
      output_dim: 128
    - name: image
      output_dim: 256
      checkpoint_path: /workspace/models/breast_MR_checkpoint.pth.tar

modalities:
  - name: tabular
    cohort_code: TCGA-BRCA
    features_files:
      - TCGA-BRCA.mirna.tsv
      - pam50.tsv
  - name: image
    tcia_cohort_name: BRCA
    data_dir: data/tcia
    n_slices: 5              # number of MRI slices to sample per patient

training:
  max_epochs: 50
  learning_rate: 0.0001
  weight_decay: 0.00001
  batch_size: 8              # smaller batch recommended — imaging tensors are large
  accelerator: auto
  early_stopping_patience: 10
  use_class_weights: true
  scheduler: cosine
  seed: 42

output:
  dir: outputs
  experiment_name: tcga_brca_multimodal
  save_every_n_epochs: 5
```

### Key options

| Option | Description |
|--------|-------------|
| `model.encoders[image].checkpoint_path` | Path to the FM-BCMRI `.pth.tar` checkpoint |
| `model.freeze_encoders` | `true` to freeze both RNA BERT and FM-BCMRI backbones |
| `model.modality_dropout_prob` | Randomly drop a modality during training to improve robustness; at least one modality is always kept |
| `modalities[image].n_slices` | Number of MRI slices sampled per patient per forward pass |
| `training.batch_size` | Keep low (8–16) when imaging is enabled — image tensors are memory-intensive |
| `training.use_class_weights` | Inverse-frequency class weighting — recommended given the small patient overlap dataset |
| `splits_dir` | Path to a folder with `train.txt`, `test.txt`, `validation.txt` for fixed splits |

---

## Data Prerequisites

In addition to the tabular data, imaging data must be downloaded:

```bash
# Tabular (miRNA + PAM50 labels)
oncolearn download --xena --cohorts BRCA --category mirna_seq --unzip --output ./data/xenabrowser
oncolearn download --xena --cohorts BRCA --category clinical --unzip --output ./data/xenabrowser

# Imaging (TCIA)
oncolearn download --tcia --cohorts BRCA --yes --output ./data/tcia
```

Expected layout after downloading:

```
data/
├── xenabrowser/
│   └── TCGA-BRCA/
│       ├── TCGA-BRCA.mirna.tsv
│       └── pam50.tsv
└── tcia/
    └── TCGA-BRCA/
        └── TCIA_TCGA-BRCA_*/
            └── TCGA-BRCA/
```

---

## Training

### Quickstart (shorthand variant)

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

### With a custom config

```bash
python -m oncolearn.trainer --config data/configs/tcga_brca_multimodal.yaml
```

### In Docker (WSL2/AMD)

```bash
docker compose --profile prod-amd run --rm -it pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

---

## Expected Output

```
Epoch 2/50  ━━━━━━━━━━━━━━━━━ 4/4
  train_loss: 1.512
  val_loss:   1.601
  val_acc:    0.200
```

> The effective dataset is smaller than the tabular-only variant because only patients present in **both** the Xena Browser and TCIA datasets are included (inner join on `patient_id`).

Checkpoints are saved to `outputs/tcga_brca_multimodal/`:
- `best_model.ckpt` — best validation accuracy
- `epoch_N.ckpt` — periodic snapshots

---

See the [Training guide](../guides/Training) for a full breakdown of arguments and output format, and the [Docker guide](../guides/Docker) for all available services.
