# `oncolearn tcia`

Commands for TCIA (The Cancer Imaging Archive) imaging data.

```
oncolearn tcia <command>

Commands:
  download     Download TCIA imaging data (manifests and/or images)
  preprocess   Split TCIA manifest files for parallel downloads
```

---

## `oncolearn tcia download`

Download TCIA imaging manifests and/or images.

### Usage

```bash
oncolearn tcia download (--cohorts CODES | --all | --list) [options]
```

### Arguments

| Flag | Description |
|------|-------------|
| `--cohorts CODES` | Comma-separated cohort codes (e.g., `BRCA,LUAD`) |
| `--all` | Download all available cohorts |
| `--list` | List available cohorts and exit |
| `--manifest-only` | Download only manifest files, not images |
| `--manifest PATH` | Path to existing manifest file to use for image download |
| `--unzip` | Extract gzipped files after download |
| `--yes`, `-y` | Skip confirmation prompts |
| `--output DIR` | Custom output directory |
| `--seed INT` | Random seed for reproducibility |

### Examples

```bash
# Download manifest and images for BRCA
oncolearn tcia download --cohorts BRCA

# Manifest only (no image download)
oncolearn tcia download --cohorts BRCA --manifest-only --output ./data/tcia

# Download images using an existing manifest
oncolearn tcia download --cohorts BRCA --manifest /path/to/manifest.tcia

# Download all cohorts without confirmation
oncolearn tcia download --all --yes

# List available TCIA cohorts
oncolearn tcia download --list
```

> **Note:** TCIA image downloads prompt for confirmation before downloading large datasets. Use `--yes` to skip.

---

## `oncolearn tcia preprocess`

Split a TCIA manifest file into multiple non-overlapping manifests for parallel or distributed downloads.

### Usage

```bash
oncolearn tcia preprocess --manifest PATH --split N [--seed INT]
```

### Arguments

| Flag | Description |
|------|-------------|
| `--manifest PATH` | Path to the TCIA manifest file to split (required) |
| `--split N` | Number of splits to create (must be >= 2, required) |
| `--seed INT` | Random seed for reproducibility |

### Examples

```bash
# Split a manifest into 4 parts
oncolearn tcia preprocess --manifest /path/to/manifest.tcia --split 4

# Reproducible split with a fixed seed
oncolearn tcia preprocess --manifest /path/to/manifest.tcia --split 4 --seed 42
```

Output files are written next to the original manifest:
```
manifest_split001.tcia
manifest_split002.tcia
manifest_split003.tcia
manifest_split004.tcia
```

---

## Parallel Download Workflow

Use `preprocess` to split a manifest, then run multiple `download` calls in parallel:

```bash
# Step 1: Manifest only
oncolearn tcia download --cohorts BRCA --manifest-only --output ./data/tcia

# Step 2: Split for parallel processing
oncolearn tcia preprocess --manifest ./data/tcia/BRCA/manifest.tcia --split 4

# Step 3: Download images from each split (run in parallel)
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split001.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split002.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split003.tcia --yes
oncolearn tcia download --cohorts BRCA --manifest ./data/tcia/BRCA/manifest_split004.tcia --yes
```

See the [TCIA API](../api/TCIA-API) for the underlying Python API.
