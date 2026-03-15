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
| `--variant NAME` | `v2_no_imaging` | Shorthand: `v2_no_imaging` (tabular only) |
| `--epochs N` | `10` | Override `training.max_epochs` (shorthand only) |
| `--batch_size N` | `16` | Override `training.batch_size` (shorthand only) |

## Variants

| Variant | Config | Description |
|---------|--------|-------------|
| `v2_no_imaging` | `data/configs/modeling/multimodal/tcga_brca_tabular_only.yaml` | Gene (miRNA) encoder only, XenaBrowser data |

> For multimodal training (gene + clinical + image), use `--config` directly with one of the cBioPortal configs. See [Multimodal Model](Modeling-Multimodal) for details.

## Examples

```bash
# Config-driven (recommended for multimodal)
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_cbioportal_pam50.yaml
oncolearn train --config data/configs/modeling/multimodal/tcga_brca_cbioportal_stage.yaml

# Quick shorthand — tabular only
oncolearn train --variant v2_no_imaging --epochs 10 --batch_size 8
oncolearn train --variant v2_no_imaging --epochs 50 --batch_size 16
```

## Notes

- `--config` and `--variant` are mutually exclusive; `--config` takes precedence.
- `--epochs` and `--batch_size` are only honoured when using `--variant`; they are ignored when a full config is provided.
- See [Training Pipeline](Guide-Training) for a full breakdown of config options, output format, and Docker usage.
