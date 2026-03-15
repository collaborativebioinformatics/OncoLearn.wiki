# OncoLearn CLI Reference

The OncoLearn CLI is organised around **data sources first**. Each data source (`tcia`, `xena`, `cbioportal`) is a top-level subcommand with its own sub-subcommands. General operations (`train`, `preprocess`) are also top-level.

## Top-Level Commands

```
oncolearn <command> [options]

Commands:
  train         Train a model
  preprocess    Data preprocessing commands  (multimodal kfold)
  tcia          TCIA imaging data commands  (download, preprocess)
  xena          UCSC Xena Browser data commands  (download, preprocess)
  cbioportal    cBioPortal data commands  (download)
```

---

## Command Reference

| Command | Description |
|---------|-------------|
| [`oncolearn train`](CLI-Train) | Train a model from a YAML config or shorthand variant |
| [`oncolearn preprocess multimodal kfold`](CLI-Preprocess) | Generate K-fold train/test split files for multimodal cBioPortal + TCIA data |
| [`oncolearn tcia download`](CLI-TCIA) | Download TCIA imaging manifests and images |
| [`oncolearn tcia preprocess`](CLI-TCIA) | Split manifests for parallel image downloads |
| [`oncolearn xena download`](CLI-Xena) | Download genomic/clinical data from UCSC Xena Browser |
| [`oncolearn xena preprocess`](CLI-Xena) | Generate K-fold patient-ID split files for Xena tabular data |
| [`oncolearn cbioportal download`](CLI-cBioPortal) | Download cancer study data from cBioPortal REST API |

---

## End-to-End Examples

### Tabular-only pipeline (XenaBrowser)

```bash
# Download miRNA + clinical data
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip
oncolearn xena download --cohorts BRCA --category clinical --unzip

# Train (tabular only)
oncolearn train --variant v2_no_imaging --epochs 20 --batch_size 32
```

### Full multimodal pipeline (cBioPortal + TCIA)

```bash
# Download mRNA + clinical from cBioPortal
oncolearn cbioportal download --cohorts BRCA

# Download imaging from TCIA
oncolearn tcia download --cohorts BRCA --yes

# Generate K-fold splits (intersects gene ∩ clinical ∩ image patients)
oncolearn preprocess multimodal kfold 5 --stratified --label pam50

# Train
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_cbioportal_pam50.yaml
```

### Parallel TCIA image downloads

```bash
# Step 1: Manifest only
oncolearn tcia download --cohorts BRCA --manifest-only --output ./data/tcia

# Step 2: Split for parallel processing
oncolearn tcia preprocess --manifest ./data/tcia/BRCA/manifest.tcia --split 4

# Step 3: Download images from each split in parallel
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split001.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split002.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split003.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split004.tcia --yes
```

---

## Notes

- **Category filtering** is only available for `xena download`.
- **Multimodal K-fold splits** use `oncolearn preprocess multimodal kfold` (not `xena preprocess`). The preprocess command loads the pipeline config to determine which patients are eligible across all modalities.
- **Output structure**: Downloaded data is organised by cohort and data type under `data/sources/`.
- **TCIA image downloads** prompt for confirmation before downloading large datasets. Use `--yes` to skip.
