# Docker

OncoLearn ships several Docker services for development and production use.
All services are defined in `docker-compose.yml` and built from the same `Dockerfile`.

---

## Services

| Service | Profile | GPU | Use case |
|---------|---------|-----|----------|
| `dev-nvidia` | `dev-nvidia` | NVIDIA | Interactive development |
| `dev-amd` | `dev-amd` | AMD (native Linux) | Interactive development |
| `dev-amd-wsl` | `dev-amd-wsl` | AMD (WSL2) | Interactive development |
| `dev-cpu` | `dev-cpu` | CPU only | Interactive development |
| `pytorch-prod-nvidia` | `prod-nvidia` | NVIDIA | Training (optimised image) |
| `pytorch-prod-amd-wsl` | `prod-amd` | AMD (WSL2) | Training (optimised image) |
| `pytorch-prod-cpu` | `prod-cpu` | CPU only | Training (optimised image) |

---

## Building

### Production image (AMD/WSL2 — recommended on Windows)

```bash
docker compose --profile prod-amd build pytorch-prod-amd-wsl
```

### Production image (NVIDIA)

```bash
docker compose --profile prod-nvidia build pytorch-prod-nvidia
```

### Production image (CPU only)

```bash
docker compose --profile prod-cpu build pytorch-prod-cpu
```

### Development image

```bash
docker compose --profile dev-amd-wsl build dev-amd-wsl
```

> **Note:** The first build downloads PyTorch wheels and compiles several packages.
> Subsequent builds reuse the BuildKit cache and are much faster.

---

## Training

### Via `docker compose run` (recommended)

The `pytorch-prod-amd-wsl` service has all volumes and memory limits pre-configured:

```bash
docker compose --profile prod-amd run --rm -it pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

For the full multimodal variant:

```bash
docker compose --profile prod-amd run --rm -it pytorch-prod-amd-wsl \
  python -m oncolearn.trainer --variant v1_imaging --epochs 10 --batch_size 8
```

### Via `docker run` (manual)

If you need to run outside of Compose, pass all mounts and limits explicitly:

```bash
docker run --rm -it \
  --memory 20g \
  --memory-swap 22g \
  --shm-size 2g \
  --device /dev/dxg \
  --cap-add SYS_PTRACE \
  --security-opt seccomp:unconfined \
  --ipc host \
  -e LD_LIBRARY_PATH=/usr/lib/wsl/lib \
  -v "$(pwd)/data:/workspace/data:ro" \
  -v "$(pwd)/configs:/workspace/configs:ro" \
  -v "$(pwd)/models:/workspace/models" \
  -v "$(pwd)/outputs:/workspace/outputs" \
  -v "$(pwd)/.hf-cache:/root/.cache/huggingface" \
  -v "$(pwd)/src:/workspace/src" \
  -v /usr/lib/wsl:/usr/lib/wsl:ro \
  -v /opt/rocm/lib:/opt/rocm/lib:ro \
  -e LD_LIBRARY_PATH=/opt/rocm/lib:/usr/lib/wsl/lib \
  oncolearn-pytorch-prod-amd \
  python -m oncolearn.trainer --variant v2_no_imaging --epochs 10 --batch_size 8
```

---

## Volumes

The `pytorch-prod-amd-wsl` service mounts the following directories automatically:

| Host path | Container path | Purpose |
|-----------|---------------|---------|
| `./data` | `/workspace/data` (read-only) | Input data (Xena + TCIA) |
| `./configs` | `/workspace/configs` (read-only) | Experiment configs |
| `./src` | `/workspace/src` | Live code — changes apply without rebuilding |
| `./.hf-cache` | `/root/.cache/huggingface` | Persists HuggingFace model downloads |
| `./models` | `/workspace/models` | Saved model checkpoints |
| `./outputs` | `/workspace/outputs` | Training logs and Lightning checkpoints |
| `/usr/lib/wsl` | `/usr/lib/wsl` (read-only) | WSL2 GPU libraries |
| `/opt/rocm/lib` | `/opt/rocm/lib` (read-only) | ROCm runtime libraries (`libroctx64.so`, etc.) |

---

## Notes

- **ROCm on WSL2**: ROCm works on WSL2 via `/dev/dxg` (not `/dev/kfd`/`/dev/dri` which are native Linux). The `pytorch-prod-amd-wsl` service mounts `/opt/rocm/lib` and sets `LD_LIBRARY_PATH=/opt/rocm/lib:/usr/lib/wsl/lib` automatically. Native Linux AMD services use `/dev/kfd` and `/dev/dri` instead.
- **Live code**: The `src/` volume mount means you can edit source files on the host and re-run training without rebuilding the image.
- **HuggingFace token**: RNA BERT is a gated model. Set `HF_TOKEN` in `.docker.env` to enable it; otherwise the gene encoder falls back to a linear projection automatically.
