# OncoLearn

OncoLearn is a multimodal machine learning toolkit for cancer genomics analysis and biomarker discovery. It integrates genomic, transcriptomic, clinical, and medical imaging data to enable end-to-end training of cancer classification and subtype prediction models across TCGA cohorts.

---

## Key Capabilities

| Capability | Description |
|---|---|
| **Data Acquisition** | Download TCGA genomics data from UCSC Xena Browser, imaging data from TCIA, and clinical/molecular data from cBioPortal via a unified CLI |
| **Multimodal Fusion** | Train models that jointly learn from mRNA expression, clinical features, and MRI/pathology images |
| **Pretrained Encoders** | Leverages IBM's RNA BERT (110M) for gene expression and FM-BCMRI for hierarchical 3D image encoding |
| **Pipeline DSL** | Declare data loading pipelines in plain Python — `Load`, `Join`, `Sequence`, `Log2Normalization` nodes compose into arbitrary multi-source workflows |
| **K-Fold Splits** | Generate stratified K-fold patient splits with automatic modality intersection |
| **Hyperparameter Optimisation** | Optuna-based HPO over optimizer, loss, scheduler, and model parameters, with optional cross-validation |

---

## Table of Contents

### Getting Started
- [Windows (WSL2)](Getting-Started-Windows) — Installation and setup on Windows
- [Linux](Getting-Started-Linux) — Installation and setup on Linux
- [Docker](Getting-Started-Docker) — Available services, build commands, and volume mounts

### CLI Reference
- [CLI Overview](CLI) — Top-level commands and end-to-end examples
- [train](CLI-Train) — Train a model from a config or variant shorthand
- [preprocess](CLI-Preprocess) — Generate K-fold splits for multimodal data
- [xena](CLI-Xena) — Download and preprocess UCSC Xena Browser data
- [tcia](CLI-TCIA) — Download and preprocess TCIA imaging data
- [cbioportal](CLI-cBioPortal) — Download data from cBioPortal REST API

### Modeling
- [Clinical / Tabular-Only](Modeling-Clinical) — Gene (miRNA) encoder, config reference, and quickstart
- [Multimodal](Modeling-Multimodal) — Gene + clinical + image fusion model, checkpoints, and config reference
- [Pipeline DSL](Modeling-Pipeline) — Python DSL for declaring data loading and transformation pipelines

### Guides
- [Training Pipeline](Guide-Training) — Config options, variants, Docker usage, and output format

### Python API
- [Xena Browser API](API-Xena-Browser) — Python API for genomics data download
- [TCIA API](API-TCIA) — Python API for imaging manifest and image download
- [cBioPortal API](API-cBioPortal) — Python API for cBioPortal REST data access

---

## Architecture

```
oncolearn/
├── api/
│   ├── xenabrowser/      # Xena Browser data builder & downloader
│   ├── tcia/             # TCIA imaging manifest builder & downloader
│   └── cbioportal/       # cBioPortal REST client & cohort builder
├── cli/
│   └── subcommands/      # train, tcia, xena, cbioportal, preprocess subcommands
├── config/               # YAML schema, loader, and validation
├── data/
│   ├── pipeline/         # Pipeline DSL (nodes, executor, readers, transforms)
│   ├── modules/          # DataModules: TabularDataModule, ImageDataModule, MultimodalDataModule
│   └── modalities/       # Modality loaders (DICOM, tabular)
├── registry/             # Model, encoder, dataset, and modality registries
└── modeling/
    ├── encoders/         # gene_encoder (RNA BERT), image_encoder (FM-BCMRI), tab_encoder
    ├── modules/          # fusion.py (GatedLateFusionModule), vit_3d.py
    └── models/           # GatedLateFusionClassifier (Lightning)
```
