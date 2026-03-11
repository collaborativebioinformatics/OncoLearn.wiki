# Getting Started — Linux

---

## Prerequisites

- Python 3.12 or 3.13
- [uv](https://docs.astral.sh/uv/) package manager (recommended) or pip
- CUDA GPU, AMD GPU, or CPU fallback
- Docker Engine (optional, for containerised training)

---

## Installation

### 1. Clone the repository

```bash
git clone --recurse-submodules https://github.com/collaborativebioinformatics/OncoLearn.git OncoLearn
cd OncoLearn
```

> If you forgot `--recurse-submodules`, run `git submodule update --init` afterwards.

### 2. Install ROCm (AMD GPU only)

If you have an AMD GPU, install ROCm before installing the Python dependencies. Follow the official guide:

[ROCm for Linux — AMD Radeon/Ryzen install guide](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/install/installrad/native_linux/install-radeon.html)

### 3. Install with uv (recommended)

```bash
# CPU-only (data download and EDA)
uv sync --extra cpu

# CUDA 12.8
uv sync --extra cu128

# CUDA 13.0
uv sync --extra cu130

# ROCm (AMD, native Linux)
uv sync --extra rocm

# Full multimodal stack (includes image processing and RNA BERT)
uv sync --extra multimodal
```

---

## Basic Training

### Download data first

```bash
# miRNA expression
oncolearn xena download --cohorts BRCA --category mirna_seq --unzip --output ./data/xenabrowser

# PAM50 subtype labels
oncolearn xena download --cohorts BRCA --category clinical --unzip --output ./data/xenabrowser
```

### Run training (tabular only — faster, no images required)

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

### Run training (full multimodal — tabular + imaging)

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

---

## Notes

- **RNA BERT:** The gene encoder uses a gated HuggingFace model. If you don't have access, it automatically falls back to a linear projection — training still works.
- **Issues:** If something doesn't work, please [open a GitHub issue](https://github.com/collaborativebioinformatics/OncoLearn/issues) with your OS, GPU model, and the full error output.
