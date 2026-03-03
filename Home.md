# OncoLearn

OncoLearn is a multimodal machine learning toolkit for cancer genomics analysis and biomarker discovery. It integrates genomic, transcriptomic, and medical imaging data to enable end-to-end training of cancer classification and subtype prediction models across TCGA cohorts.

---

## Key Capabilities

| Capability | Description |
|---|---|
| **Data Acquisition** | Download TCGA genomics data from UCSC Xena Browser and imaging data from TCIA via a unified CLI |
| **Multimodal Fusion** | Train models that jointly learn from miRNA expression, clinical features, and MRI/pathology images |
| **Pretrained Encoders** | Leverages IBM's RNA BERT (110M) for gene expression and MRMG for hierarchical image encoding |
| **Flexible Pipeline** | Run tabular-only or full multimodal training with a single flag |

---

## Architecture

```
oncolearn/
├── api/
│   ├── xenabrowser/      # Xena Browser data builder & downloader
│   └── tcia/             # TCIA imaging manifest builder & downloader
├── cli/                  # oncolearn CLI entrypoint
├── data/
│   ├── modalities/       # Per-modality DataModules (tabular, image)
│   └── multimodal.py     # Joins modalities on patient_id
└── modeling/
    ├── gene_encoder.py   # RNA BERT encoder
    ├── tab_encoder.py    # FT-Transformer encoder
    ├── image_encoder.py  # MRMG hierarchical image encoder
    └── fusion.py         # Gated late-fusion classifier
```

---

## Quick Links

- [Getting Started](Getting-Started) — Installation, data setup, and first run
- [CLI Reference](CLI) — Full reference for the `oncolearn` command
- [Training Pipeline](Training) — How to run and configure training
- [Xena Browser API](Xena-Browser-API) — Python API for genomics data
- [TCIA API](TCIA-API) — Python API for imaging data
