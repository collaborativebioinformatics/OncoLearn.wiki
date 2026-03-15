# Docker

OncoLearn ships several Docker services for development and production use.
All services are defined in `docker-compose.yml` and built from two Dockerfiles:
`docker/Dockerfile.dev` (development — includes Python, R, LLVM, and data tools)
and `docker/Dockerfile.prod` (production — slim PyTorch-only image).

---

## Services

| Service | Profile | GPU | Use case |
|---------|---------|-----|----------|
| `dev-cpu` | `dev-cpu` | CPU only | Interactive development |
| `dev-cuda` | `dev-cuda` | NVIDIA | Interactive development |
| `dev-rocm` | `dev-rocm` | AMD (native Linux) | Interactive development |
| `dev-rocm-wsl` | `dev-rocm-wsl` | AMD (WSL2) | Interactive development |
| `prod-cpu` | `prod-cpu` | CPU only | Training (optimised image) |
| `prod-cuda` | `prod-cuda` | NVIDIA | Training (optimised image) |
| `prod-rocm` | `prod-rocm` | AMD (native Linux) | Training (optimised image) |
| `prod-rocm-wsl` | `prod-rocm-wsl` | AMD (WSL2) | Training (optimised image) |

`dev-rocm` and `dev-rocm-wsl` share the same image (`oncolearn:dev-rocm`); the WSL2 differences (devices, library mounts, env) are handled entirely in `docker-compose.yml`. `prod-rocm` and `prod-rocm-wsl` use separate images because the ROCm PyTorch wheels differ between native Linux and WSL2.

---

## Building

Before running training you need the image available locally. You can either build it yourself or pull the pre-built image from GHCR.

### Option A — Build locally

Required if you have no access to GHCR, or want to test local Dockerfile changes. The first build takes ~30 min (downloads PyTorch wheels); subsequent builds reuse the BuildKit cache.

#### Production image (AMD/WSL2 — recommended on Windows)

```bash
docker compose --profile prod-rocm-wsl build prod-rocm-wsl
```

#### Production image (AMD/native Linux)

```bash
docker compose --profile prod-rocm build prod-rocm
```

#### Production image (NVIDIA)

```bash
docker compose --profile prod-cuda build prod-cuda
```

#### Production image (CPU only)

```bash
docker compose --profile prod-cpu build prod-cpu
```

#### Development image

```bash
# Pick whichever matches your GPU:
docker compose --profile dev-rocm-wsl build dev-rocm-wsl
docker compose --profile dev-rocm build dev-rocm
docker compose --profile dev-cuda build dev-cuda
docker compose --profile dev-cpu build dev-cpu
```

### Option B — Pull from GHCR

Faster if you just want a working image. Pre-built images are published by CI for every push to the `docker` branch and every release.

```bash
# Authenticate first (only needed once)
docker login ghcr.io

# Pull the image for your service
docker compose pull <service>
```

> **Note:** When pulling from GHCR, the `src/` directory is still volume-mounted from your local
> checkout at runtime, so your local source code is what actually runs — not what was baked into the image.

---

## Training

### Via `docker compose run` (recommended)

The services have all volumes and memory limits pre-configured. Once you have the image locally (built or pulled — see [Building](#building) above):

```bash
docker compose --profile <profile> run --rm <service> \
  python -m oncolearn.trainer --variant v2_no_imaging
```

For the full multimodal variant:

```bash
docker compose --profile <profile> run --rm <service> \
  python -m oncolearn.trainer --variant v1_imaging
```

### Via `docker run` (manual)

If you need to run outside of Compose, pass all mounts and limits explicitly (example for AMD/WSL2):

```bash
docker run --rm -it \
  --memory 20g \
  --memory-swap 22g \
  --shm-size 2g \
  --device /dev/dxg \
  --cap-add SYS_PTRACE \
  --security-opt seccomp:unconfined \
  --ipc host \
  -e LD_LIBRARY_PATH=/opt/rocm/lib:/usr/lib/wsl/lib \
  -e TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1 \
  -v "$(pwd)/data:/workspace/data:ro" \
  -v "$(pwd)/data/configs:/workspace/data/configs" \
  -v "$(pwd)/models:/workspace/models" \
  -v "$(pwd)/outputs:/workspace/outputs" \
  -v "$(pwd)/.hf-cache:/root/.cache/huggingface" \
  -v "$(pwd)/src:/workspace/src" \
  -v /usr/lib/wsl:/usr/lib/wsl:ro \
  -v /usr/lib/wsl/lib/libdxcore.so:/usr/lib/libdxcore.so:ro \
  -v /opt/rocm/lib:/opt/rocm/lib:ro \
  ghcr.io/collaborativebioinformatics/oncolearn:prod-rocm-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging
```

---

## Volumes

The prod services mount the following directories automatically:

| Host path | Container path | Purpose |
|-----------|---------------|---------|
| `./data` | `/workspace/data` (read-only) | Input data (Xena + TCIA) |
| `./data/configs` | `/workspace/data/configs` | Experiment configs (writable override within data) |
| `./src` | `/workspace/src` | Live code — changes apply without rebuilding |
| `./.hf-cache` | `/root/.cache/huggingface` | Persists HuggingFace model downloads |
| `./models` | `/workspace/models` | Saved model checkpoints |
| `./outputs` | `/workspace/outputs` | Training logs and Lightning checkpoints |
| `/usr/lib/wsl` | `/usr/lib/wsl` (read-only) | WSL2 GPU libraries *(rocm-wsl only)* |
| `/usr/lib/wsl/lib/libdxcore.so` | `/usr/lib/libdxcore.so` (read-only) | DirectX Core library *(rocm-wsl only)* |
| `/opt/rocm/lib` | `/opt/rocm/lib` (read-only) | ROCm runtime libraries *(rocm variants only)* |

---

## VS Code Dev Containers

Each service has a matching Dev Container configuration under `.devcontainer/`.
To open one in VS Code:

1. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
2. Open the Command Palette (`Ctrl+Shift+P`) → **Dev Containers: Open Folder in Container…**
3. VS Code will prompt you to select a configuration — pick the one matching your GPU

| Dev Container | Docker service | GPU |
|---------------|---------------|-----|
| `dev-cpu` | `dev-cpu` | CPU only |
| `dev-cuda` | `dev-cuda` | NVIDIA |
| `dev-rocm` | `dev-rocm` | AMD (native Linux) |
| `dev-rocm-wsl` | `dev-rocm-wsl` | AMD (WSL2) |

Dev containers expose Jupyter Lab on port `8888` (dev variants) and TensorBoard on port `6006` (production variants).

---

## Dockerfile Architecture

Both Dockerfiles use multi-stage builds to keep final images small and build layers cached efficiently:

**`docker/Dockerfile.dev`** stages:
- `llvm-builder` — compiles LLVM 20 (needed by some Python packages)
- `nbia-builder` — downloads the NBIA Data Retriever
- `pdc-builder` — downloads the PDC CLI client
- `python-builder-base` — installs all Python deps with CPU torch
- `python-builder-gpu` — reinstalls torch with the requested GPU variant
- `r-builder` — installs R packages via renv
- `dev-base` *(published to GHCR as `oncolearn:dev-base`)* — assembles the runtime image with CPU torch
- `dev` — overwrites the CPU venv with the GPU-specific venv

**`docker/Dockerfile.prod`** stages:
- `pytorch-prod-builder-base` — installs Python deps with CPU torch
- `pytorch-prod-builder-gpu` — reinstalls torch with the GPU variant (removes torch for ROCm WSL builds)
- `rocm-wsl-wheels` — downloads ROCm 7.2 LW wheels (cached separately to avoid re-downloads)
- `pytorch-prod-base` *(published to GHCR as `oncolearn:prod-base`)* — slim runtime image with CPU torch
- `pytorch-prod` — overwrites venv with GPU variant; installs ROCm wheels for WSL2 AMD builds

---

## Notes

- **ROCm on WSL2**: ROCm works on WSL2 via `/dev/dxg` (not `/dev/kfd`/`/dev/dri` which are native Linux). The `prod-rocm-wsl` service mounts `/opt/rocm/lib` and sets `LD_LIBRARY_PATH=/opt/rocm/lib:/usr/lib/wsl/lib` automatically. Native Linux AMD services (`dev-rocm`, `prod-rocm`) use `/dev/kfd` and `/dev/dri` instead.
- **Live code**: The `src/` volume mount means you can edit source files on the host and re-run training without rebuilding the image.
- **HuggingFace token**: RNA BERT is a gated model. Pass `HF_TOKEN` via the environment before running Compose (e.g. `HF_TOKEN=hf_... docker compose --profile prod-rocm-wsl run ...`), or add it to a `.env` file in the repo root (Compose loads it automatically). Without a token the gene encoder falls back to a linear projection automatically.
