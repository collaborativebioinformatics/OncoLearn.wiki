# OncoLearn CLI Reference

The OncoLearn CLI is organised around **data sources first**. Each data source (`tcia`, `xena`, `cbioportal`) is a top-level subcommand with its own sub-subcommands. General operations (`train`) are also top-level.

## Top-Level Commands

```
oncolearn <command> [options]

Commands:
  train         Train a model
  tcia          TCIA imaging data commands  (download, preprocess)
  xena          UCSC Xena Browser data commands  (download, preprocess)
  cbioportal    cBioPortal data commands  (download)
```

---

## Command Reference

| Command | Description |
|---------|-------------|
| [`oncolearn train`](CLI-Train) | Train a model from a YAML config or shorthand variant |
| [`oncolearn tcia download`](CLI-TCIA) | Download TCIA imaging manifests and images |
| [`oncolearn tcia preprocess`](CLI-TCIA) | Split manifests for parallel image downloads |
| [`oncolearn xena download`](CLI-Xena) | Download genomic/clinical data from UCSC Xena Browser |
| [`oncolearn xena preprocess`](CLI-Xena) | Generate K-fold patient-ID split files |
| [`oncolearn cbioportal download`](CLI-cBioPortal) | Download cancer study data from cBioPortal REST API |

---

## End-to-End Examples

### Tabular-only pipeline

```bash
# Download miRNA + PAM50 data
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip
oncolearn xena download --cohorts BRCA --category clinical --unzip

# Train (tabular only)
oncolearn train --variant v2_no_imaging --epochs 20 --batch_size 32
```

### Full multimodal pipeline

```bash
# Tabular
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip
oncolearn xena download --cohorts BRCA --category clinical --unzip

# Imaging
oncolearn tcia download --cohorts BRCA --yes

# Generate K-fold splits (intersects gene ∩ image ∩ clinical patients)
oncolearn xena preprocess --config data/configs/modeling/multimodal/tcga_brca_multimodal.yaml --n_splits 5

# Train
oncolearn train --variant v1_imaging --epochs 10 --batch_size 8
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
- **K-fold preprocess** requires clinical stage labels in the config's clinical modality for stratification.
- **Output structure**: Downloaded data is organised by cohort and data type in the output directory.
- **TCIA image downloads** prompt for confirmation before downloading large datasets. Use `--yes` to skip.
