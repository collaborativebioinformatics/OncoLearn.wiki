# OncoLearn

OncoLearn is a multimodal machine learning toolkit for cancer genomics analysis and biomarker discovery. It integrates genomic, transcriptomic, and medical imaging data to enable end-to-end training of cancer classification and subtype prediction models across TCGA cohorts.

---

## Key Capabilities

| Capability | Description |
|---|---|
| **Data Acquisition** | Download TCGA genomics data from UCSC Xena Browser, imaging data from TCIA, and clinical/molecular data from cBioPortal via a unified CLI |
| **Multimodal Fusion** | Train models that jointly learn from miRNA expression, clinical features, and MRI/pathology images |
| **Pretrained Encoders** | Leverages IBM's RNA BERT (110M) for gene expression and FM-BCMRI for hierarchical 3D image encoding |
| **Flexible Pipeline** | Run tabular-only or full multimodal training from a YAML config or a single shorthand flag |
| **K-Fold Splits** | Generate stratified K-fold patient splits with automatic modality intersection |
| **Hyperparameter Optimisation** | Optuna-based HPO over optimizer, loss, and model parameters |

---

## Table of Contents

### Getting Started
- [Windows (WSL2)](getting_started/Windows) — Installation and setup on Windows
- [Linux](getting_started/Linux) — Installation and setup on Linux

### CLI Reference
- [CLI Overview](cli/CLI) — Top-level commands and end-to-end examples
- [train](cli/Train) — Train a model from a config or variant shorthand
- [xena](cli/Xena) — Download and preprocess UCSC Xena Browser data
- [tcia](cli/TCIA) — Download and preprocess TCIA imaging data
- [cbioportal](cli/cBioPortal) — Download data from cBioPortal REST API

### Modeling
- [Clinical / Tabular-Only](modeling/Clinical) — Gene (miRNA) encoder, config reference, and quickstart
- [Multimodal](modeling/Multimodal) — Gene + image fusion model, checkpoints, and config reference

### Guides
- [Training Pipeline](guides/Training) — Config options, variants, Docker usage, and output format
- [Docker](guides/Docker) — Available services, build commands, and volume mounts

### Python API
- [Xena Browser API](api/Xena-Browser-API) — Python API for genomics data download
- [TCIA API](api/TCIA-API) — Python API for imaging manifest and image download
- [cBioPortal API](api/cBioPortal-API) — Python API for cBioPortal REST data access

---

## Architecture

```
oncolearn/
├── api/
│   ├── xenabrowser/      # Xena Browser data builder & downloader
│   ├── tcia/             # TCIA imaging manifest builder & downloader
│   └── cbioportal/       # cBioPortal REST client & cohort builder
├── cli/
│   └── subcommands/      # train, tcia, xena, cbioportal subcommands
├── config/               # YAML schema, loader, and validation
├── data/
│   ├── modalities/       # Per-modality DataModules (tabular, image, clinical)
│   └── multimodal.py     # Joins modalities on patient_id
└── modeling/
    ├── encoders/         # gene_encoder, image_encoder, tab_encoder
    ├── modules/          # fusion.py (GatedLateFusionModule), vit_3d.py
    └── models/           # GatedLateFusionClassifier (Lightning)
```
