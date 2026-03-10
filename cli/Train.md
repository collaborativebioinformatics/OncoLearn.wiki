# `oncolearn train`

Train an OncoLearn model from a YAML config or a named variant shorthand.

## Usage

```bash
oncolearn train [--config PATH | --variant NAME] [--epochs N] [--batch_size N]
```

## Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--config PATH` | — | Path to a YAML config (takes precedence over `--variant`) |
| `--variant NAME` | `v2_no_imaging` | Shorthand: `v1_imaging` or `v2_no_imaging` |
| `--epochs N` | *(from config)* | Override `training.max_epochs` (shorthand only) |
| `--batch_size N` | *(from config)* | Override `training.batch_size` (shorthand only) |

## Variants

| Variant | Config | Description |
|---------|--------|-------------|
| `v2_no_imaging` | `data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml` | Gene (miRNA) encoder only |
| `v1_imaging` | `data/configs/modeling/multimodal/tcga_brca_multimodal.yaml` | Gene + image encoder fusion |

## Examples

```bash
# Config-driven (recommended)
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml

# Quick shorthand — tabular only
oncolearn train --variant v2_no_imaging --epochs 10 --batch_size 8

# Quick shorthand — full multimodal (requires imaging data)
oncolearn train --variant v1_imaging --epochs 20 --batch_size 8
```

## Notes

- `--config` and `--variant` are mutually exclusive; `--config` takes precedence.
- `--epochs` and `--batch_size` are only honoured when using `--variant`; they are ignored when a full config is provided.
- See [Training Pipeline](../guides/Training) for a full breakdown of config options, output format, and Docker usage.
