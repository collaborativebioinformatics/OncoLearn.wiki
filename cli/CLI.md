# OncoLearn CLI

The OncoLearn CLI provides a comprehensive toolkit for cancer genomics data analysis and biomarker discovery.

## Overview

The CLI is organized into subcommands for different operations:
- **download**: Download cancer data from various sources (UCSC Xena Browser, TCIA)
- **preprocess**: Preprocessing utilities for downloaded data

## Installation

The CLI is available after installing the oncolearn package:

```bash
oncolearn --help
```

---

# Download Command

Download cancer data from various sources including UCSC Xena Browser and TCIA (The Cancer Imaging Archive).

## Basic Usage

```bash
oncolearn download [--xena | --tcia] [options]
```

## Data Sources

### UCSC Xena Browser (`--xena`)

Download genomics, transcriptomics, and clinical data from the UCSC Xena Browser.

### TCIA (`--tcia`)

Download medical imaging data and manifests from The Cancer Imaging Archive.

---

## Xena Browser Download

### Download a Single Cohort

```bash
oncolearn download --xena --cohorts BRCA
```

### Download Multiple Cohorts

```bash
oncolearn download --xena --cohorts BRCA,LUAD,ACC
```

### Download All Available Cohorts

```bash
oncolearn download --xena --all
```

### List Available Cohorts

```bash
oncolearn download --xena --list
```

### Download with Category Filter

Download only specific data types:

```bash
oncolearn download --xena --cohorts BRCA --category mutation
oncolearn download --xena --cohorts BRCA --category mrna_seq
oncolearn download --xena --cohorts BRCA --category clinical
```

### Download Specific Datasets by ID

```bash
oncolearn download --xena --cohorts BRCA --ids dataset_id_1,dataset_id_2
```

### Download to Custom Directory

```bash
oncolearn download --xena --cohorts BRCA --output /path/to/output
```

### Extract Gzipped Files After Download

```bash
oncolearn download --xena --cohorts BRCA --unzip
```

### Download Gene Mapping Files

```bash
oncolearn download --xena --cohorts BRCA --mapping
```

### Download Raw Data Files

```bash
oncolearn download --xena --cohorts BRCA --raw
```

### Xena Flags Summary

| Flag | Description |
|------|-------------|
| `--cohorts CODES` | Comma-separated cohort codes (e.g., BRCA,LUAD) |
| `--all` | Download all available cohorts |
| `--list` | List available cohorts and exit |
| `--category TYPE` | Filter datasets by category (see categories below) |
| `--ids IDS` | Specific dataset IDs to download, comma-separated |
| `--output DIR` | Custom output directory |
| `--unzip` | Extract gzipped files after download |
| `--mapping` | Download gene mapping files |
| `--raw` | Download raw data files |

---

## TCIA Download

### Download Manifest and Images (Default)

By default, TCIA downloads both the manifest and images:

```bash
oncolearn download --tcia --cohorts BRCA
```

### Download Manifest Only

Download only the manifest file without images:

```bash
oncolearn download --tcia --cohorts BRCA --manifest-only
```

### Download Images from Existing Manifest

Use an existing manifest file to download images:

```bash
oncolearn download --tcia --cohorts BRCA --manifest /path/to/manifest.tcia
```

### Download Multiple TCIA Cohorts

```bash
oncolearn download --tcia --cohorts BRCA,LUAD,ACC
```

### Download All TCIA Cohorts

```bash
oncolearn download --tcia --all
```

### List Available TCIA Cohorts

```bash
oncolearn download --tcia --list
```

### Skip Confirmation Prompts

```bash
oncolearn download --tcia --cohorts BRCA --yes
```

### Extract Gzipped Files

```bash
oncolearn download --tcia --cohorts BRCA --unzip
```

### TCIA Flags Summary

| Flag | Description |
|------|-------------|
| `--cohorts CODES` | Comma-separated cohort codes (e.g., BRCA,LUAD) |
| `--all` | Download all available cohorts |
| `--list` | List available cohorts and exit |
| `--output DIR` | Custom output directory |
| `--manifest-only` | Download only manifest files, not images |
| `--manifest PATH` | Path to existing manifest for image download |
| `--unzip` | Extract gzipped files after download |
| `--yes`, `-y` | Skip confirmation prompts |

---

## Data Categories

Available data categories for filtering (Xena only):

| Category | Description |
|----------|-------------|
| `image` | Medical imaging data |
| `clinical` | Clinical/phenotype data |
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
| `manifest` | Manifest files |
| `multimodal` | Combined data types |

---

# Preprocess Command

Preprocessing utilities for OncoLearn data, including manifest splitting and data preparation.

## Basic Usage

```bash
oncolearn preprocess [--tcia] [options]
```

---

## TCIA Manifest Splitting

Split a TCIA manifest file into multiple non-overlapping manifests for parallel downloads or distributed processing.

### Split Manifest into N Parts

```bash
oncolearn preprocess --tcia --manifest /path/to/manifest.tcia --split 4
```

This creates 4 manifest files:
- `manifest_split001.tcia`
- `manifest_split002.tcia`
- `manifest_split003.tcia`
- `manifest_split004.tcia`

### Split with Random Seed

For reproducible splits:

```bash
oncolearn preprocess --tcia --manifest /path/to/manifest.tcia --split 4 --seed 42
```

### Preprocess Flags Summary

| Flag | Description |
|------|-------------|
| `--tcia` | Preprocess TCIA data (required) |
| `--manifest PATH` | Path to the manifest file to process (required) |
| `--split N` | Number of splits to create (must be >= 2, required) |
| `--seed INT` | Random seed for reproducibility (optional) |

---

## Complete Examples

### Example 1: Download and Extract Xena Data

```bash
# Download BRCA genomics data and extract files
oncolearn download --xena --cohorts BRCA --unzip --output ./data/xena
```

### Example 2: Download Only Mutation Data

```bash
# Download only mutation datasets for multiple cohorts
oncolearn download --xena --cohorts BRCA,LUAD,KIRC --category mutation
```

### Example 3: Download TCIA Images in Parallel

```bash
# Step 1: Download manifest
oncolearn download --tcia --cohorts BRCA --manifest-only --output ./data/tcia

# Step 2: Split manifest for parallel processing
oncolearn preprocess --tcia --manifest ./data/tcia/BRCA/manifest.tcia --split 4

# Step 3: Download images from each split (can be run in parallel)
oncolearn download --tcia --manifest ./data/tcia/BRCA/manifest_split001.tcia --yes
oncolearn download --tcia --manifest ./data/tcia/BRCA/manifest_split002.tcia --yes
# ... etc
```

### Example 4: Download All Data Types for a Cohort

```bash
# Download genomics from Xena
oncolearn download --xena --cohorts BRCA --unzip --output ./data

# Download imaging from TCIA
oncolearn download --tcia --cohorts BRCA --yes --output ./data
```

### Example 5: Explore Available Data

```bash
# List all available cohorts from both sources
oncolearn download --xena --list
oncolearn download --tcia --list
```

---

## Notes

- **TCIA Image Downloads**: By default, TCIA downloads both manifests and images. Use `--manifest-only` to download only manifests.
- **Confirmation Prompts**: TCIA downloads prompt for confirmation before downloading large image datasets. Use `--yes` to skip.
- **Parallel Downloads**: Split TCIA manifests to enable parallel downloads across multiple machines or processes.
- **Data Categories**: Category filtering is only available for Xena Browser downloads.
- **Output Structure**: Downloaded data is organized by cohort and data type in the output directory.
