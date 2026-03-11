# Getting Started — Windows

OncoLearn on Windows requires **WSL2** (Windows Subsystem for Linux). Native Windows is not supported.

> **Tested configuration:** Only WSL2 with an AMD GPU (ROCm via `pytorch-prod-amd-wsl`) has been tested.
> If you run into issues on another configuration, please [open a GitHub issue](https://github.com/collaborativebioinformatics/OncoLearn/issues).

---

## Prerequisites

- Windows 10 or Windows 11
- [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) with Ubuntu 22.04 or later
- AMD GPU (WSL-AMD tested) **or** CPU-only fallback
- [Docker Desktop](https://docs.docker.com/desktop/windows/install/) with WSL2 backend enabled (recommended)
- Python 3.12 or 3.13 inside WSL (or use Docker — see below)

All commands below are run inside a **WSL2 terminal** unless stated otherwise.

---

## Installation

### 1. Clone the repository

```bash
git clone --recurse-submodules https://github.com/collaborativebioinformatics/OncoLearn.git OncoLearn
cd OncoLearn
```

> If you forgot `--recurse-submodules`, run `git submodule update --init` afterwards.

### 2. Install ROCm (AMD GPU only)

If you have an AMD GPU, install ROCm for WSL2 before installing the Python dependencies. Follow the official guide:

[ROCm for WSL2 — AMD Radeon/Ryzen install guide](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/install/installrad/wsl/install-pytorch.html)

### 3. Install with uv (recommended)

```bash
# CPU-only (data download and EDA)
uv sync --extra cpu --extra multimodal

# ROCm (AMD, WSL2 — only tested configuration on Windows)
uv sync --extra rocm --extra multimodal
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

### Run training (tabular only — no GPU required)

```bash
python -m oncolearn.trainer --variant v2_no_imaging --epochs 20 --batch_size 32
```

### Run training (full multimodal)

```bash
python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

---

## Docker (recommended on Windows)

The Docker workflow is the recommended way to train on Windows/WSL2. It handles all ROCm library paths automatically.

```bash
# Build once (downloads PyTorch wheels — takes ~30 min)
docker compose --profile prod-amd build pytorch-prod-amd-wsl

# Run training
docker compose --profile prod-amd run --rm -it pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

See the [Docker guide](Guide-Docker) for all services, volume mounts, and manual `docker run` commands.

---

## Notes

- **WSL-AMD only tested:** Other GPU configurations (NVIDIA, CPU) are untested on Windows. They may work but are unsupported.
- **Issues:** If something doesn't work, please [open a GitHub issue](https://github.com/collaborativebioinformatics/OncoLearn/issues) with your WSL version (`wsl --version`), GPU model, and the full error output.
