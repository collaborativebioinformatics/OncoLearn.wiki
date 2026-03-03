# Getting Started

This guide walks through installing OncoLearn, downloading data, and running your first training job.

---

## Prerequisites

- Python 3.12 or 3.13
- [uv](https://docs.astral.sh/uv/) package manager (recommended) or pip
- For multimodal training: CUDA GPU or AMD GPU (CPU fallback available)
- For Docker: Docker Engine with WSL2 (Windows) or native Linux

---

## Installation

### With uv (recommended)

```bash
# Clone the repository
git clone <repo-url> OncoLearn
cd OncoLearn

# CPU-only (data download and EDA)
uv sync --extra cpu

# CUDA 12.8
uv sync --extra cu128

# CUDA 13.0
uv sync --extra cu130

# ROCm (AMD, native Linux only)
uv sync --extra rocm

# Full multimodal stack (includes image processing and RNA BERT)
uv sync --extra multimodal
```

### With pip

```bash
pip install -e ".[multimodal]"
```

> **Note:** The `bmfm-targets` (RNA BERT) dependency is installed from `submodules/biomed-multi-omic`. Clone with `--recurse-submodules` or run `git submodule update --init` before installing.

---

## Step 1 — Download Data

### Genomic data (Xena Browser)

```bash
# miRNA expression for TCGA-BRCA
oncolearn download --xena --cohorts BRCA --category mirna_seq --unzip --output ./data/xenabrowser

# PAM50 subtype labels
oncolearn download --xena --cohorts BRCA --category clinical --unzip --output ./data/xenabrowser
```

### Imaging data (TCIA) — optional

```bash
# Download manifest and images
oncolearn download --tcia --cohorts BRCA --yes --output ./data/tcia
```

For large image datasets, consider splitting the manifest for parallel downloads:

```bash
oncolearn preprocess --tcia --manifest ./data/tcia/BRCA/manifest.tcia --split 4

# Then download each split in parallel
oncolearn download --tcia --manifest ./data/tcia/BRCA/manifest_split001.tcia --yes
oncolearn download --tcia --manifest ./data/tcia/BRCA/manifest_split002.tcia --yes
```

See the [CLI Reference](CLI) for all available flags.

---

## Step 2 — Run Training

### Tabular only (faster, no images required)

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

### Full multimodal (tabular + imaging)

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

See the [Training Pipeline](Training) page for a full breakdown of arguments, variants, and expected output.

---

## Step 3 — Docker (WSL2)

If you are on Windows with WSL2, the recommended way to run training is via the pre-built Docker image:

```bash
# Build (one-time, ~30 minutes due to ROCm PyTorch download)
docker compose --profile prod-amd build pytorch-prod-amd

# Run training
docker run --rm \
  --shm-size=2g \
  --device /dev/dxg \
  -v "$(pwd)/data:/workspace/data:ro" \
  -v "$(pwd)/src:/workspace/src" \
  -v "$(pwd)/.hf-cache:/root/.cache/huggingface" \
  -v "$(pwd)/outputs:/workspace/outputs" \
  -e LD_LIBRARY_PATH=/usr/lib/wsl/lib \
  -v /usr/lib/wsl:/usr/lib/wsl:ro \
  oncolearn-pytorch-prod-amd:latest \
  python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

> ROCm does not work on WSL2. Training automatically falls back to CPU.

---

## Expected Data Layout

After downloading, your `data/` directory should look like:

```
data/
├── xenabrowser/
│   └── TCGA-BRCA/
│       ├── TCGA-BRCA.mirna.tsv
│       └── pam50.tsv
└── tcia/                          # optional
    └── TCGA-BRCA/
        └── TCIA_TCGA-BRCA_*/
            └── TCGA-BRCA/
```

---

## Next Steps

- [Training Pipeline](Training) — Configure epochs, batch size, and variants
- [Xena Browser API](Xena-Browser-API) — Use the Python API to download data programmatically
- [TCIA API](TCIA-API) — Download and manage imaging manifests from Python
