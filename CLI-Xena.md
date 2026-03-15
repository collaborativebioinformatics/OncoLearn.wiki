# `oncolearn xena`

Commands for UCSC Xena Browser genomic and clinical data.

```
oncolearn xena <command>

Commands:
  download     Download cohorts from UCSC Xena Browser
  preprocess   Generate K-fold training splits from Xena tabular data
```

---

## `oncolearn xena download`

Download genomic, transcriptomic, or clinical data from the UCSC Xena Browser.

### Usage

```bash
oncolearn xena download (--cohorts CODES | --all | --list) [options]
```

### Arguments

| Flag | Description |
|------|-------------|
| `--cohorts CODES` | Comma-separated cohort codes (e.g., `BRCA,LUAD`) |
| `--all` | Download all available cohorts |
| `--list` | List available cohorts and exit |
| `--category TYPE` | Filter datasets by category (see [Data Categories](#data-categories)) |
| `--ids IDS` | Specific dataset IDs to download, comma-separated |
| `--output DIR` | Custom output directory |
| `--unzip` | Extract gzipped files after download |
| `--mapping` | Download gene mapping files |
| `--raw` | Download raw data files |
| `--yes`, `-y` | Skip confirmation prompts |

### Examples

```bash
# Download miRNA expression for BRCA and extract files
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip

# Download clinical/PAM50 labels
oncolearn xena download --cohorts BRCA --category clinical --unzip

# Download multiple cohorts
oncolearn xena download --cohorts BRCA,LUAD,ACC

# Download only mutation data
oncolearn xena download --cohorts BRCA --category mutation

# List available cohorts
oncolearn xena download --list

# Download to a custom directory
oncolearn xena download --cohorts BRCA --output ./data/xenabrowser
```

---

## `oncolearn xena preprocess`

Generate stratified K-fold patient-ID split files from a Xena tabular config. Reads patient IDs from the tabular modality and uses clinical stage labels for stratification.

> **For multimodal (cBioPortal + TCIA) configs**, use [`oncolearn preprocess multimodal kfold`](CLI-Preprocess) instead — it intersects gene ∩ clinical ∩ image patient sets across all three sources.

### Usage

```bash
oncolearn xena preprocess --config PATH [--n_splits N] [--val_fraction F] [--output_dir DIR] [--seed INT]
```

### Arguments

| Flag | Default | Description |
|------|---------|-------------|
| `--config PATH` | *(required)* | Path to an OncoLearn YAML config |
| `--n_splits N` | `5` | Number of folds |
| `--val_fraction F` | `0.1` | Fraction of each train fold reserved for validation |
| `--output_dir DIR` | `data/configs/modeling/multimodal/splits/kfold/` | Root output directory |
| `--seed INT` | *(from config)* | Random seed for reproducibility |

### Examples

```bash
# Generate 5-fold splits (tabular-only config)
oncolearn xena preprocess --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml

# 10-fold with a fixed seed
oncolearn xena preprocess \
  --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml \
  --n_splits 10 --seed 42

# Tabular-only config — 5-fold splits from Xena data
oncolearn xena preprocess --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml --n_splits 5
```

Output files are written under the output directory:
```
splits/kfold/
  fold_0/
    train.txt
    validation.txt
    test.txt
  fold_1/
    ...
```

After running, add the fold directory to your YAML config:
```yaml
splits_dir: data/configs/modeling/multimodal/splits/kfold/fold_0
```

---

## Data Categories

Available category filters for `--category`:

| Category | Description |
|----------|-------------|
| `clinical` | Clinical / phenotype data |
| `mrna_seq`, `mrna` | mRNA sequencing data |
| `dna_seq`, `dna` | DNA sequencing data |
| `mirna_seq`, `mirna` | microRNA sequencing data |
| `protein` | Protein expression data |
| `methylation` | DNA methylation data |
| `cnv` | Copy number variation |
| `mutation` | Somatic mutations |
| `snp` | SNP data |
| `transcriptome` | Transcriptome data |
| `metabolomics` | Metabolomics data |
| `proteomics` | Proteomics data |
| `genomics` | General genomics data |
| `image` | Medical imaging data |
| `manifest` | Manifest files |
| `multimodal` | Combined data types |

See the [Xena Browser API](Xena-Browser-API) for the underlying Python API.
