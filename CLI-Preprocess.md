# `oncolearn preprocess`

Commands for generating patient-ID split files for model training and evaluation.

```
oncolearn preprocess <command>

Commands:
  multimodal   Preprocessing commands for multimodal (cBioPortal + TCIA) data
```

---

## `oncolearn preprocess multimodal kfold`

Generate K-fold train/test patient-ID split files from a multimodal cBioPortal + TCIA config. Loads the clinical, gene expression, and imaging modalities, intersects their patient sets, then writes one `train.txt` and `test.txt` per fold.

Each fold is a standard K-fold partition — test size is approximately `1/n_splits` of the full patient set. No validation split is produced (unlike [`oncolearn xena preprocess`](CLI-Xena)).

### Usage

```bash
oncolearn preprocess multimodal kfold [n_splits] --label <pam50|stage> [options]
```

### Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `n_splits` | `5` | Number of folds |
| `--label pam50\|stage` | *(required)* | Label task — determines which config and pipeline are loaded |
| `--stratified` | off | Use `StratifiedKFold` (preserves class proportions per fold); default is plain `KFold` |
| `--output DIR` | `data/configs/modeling/multimodal/splits/<label>/kfold` | Root output directory |
| `--seed INT` | `42` | Random seed for reproducibility |

### Label → Config Mapping

| `--label` | Config loaded |
|-----------|---------------|
| `stage` | `data/configs/modeling/multimodal/tcga_brca_cbioportal_stage.yaml` |
| `pam50` | `data/configs/modeling/multimodal/tcga_brca_cbioportal_pam50.yaml` |

### Examples

```bash
# 5-fold stratified splits for AJCC stage
oncolearn preprocess multimodal kfold 5 --stratified --label stage

# 5-fold (unstratified) splits for PAM50 subtypes
oncolearn preprocess multimodal kfold 5 --label pam50

# Custom output directory and seed
oncolearn preprocess multimodal kfold 10 --stratified --label stage \
  --output data/configs/modeling/multimodal/splits/stage/kfold_10fold \
  --seed 0
```

### Output Structure

```
splits/<label>/kfold/
  fold_0/
    train.txt
    test.txt
  fold_1/
    train.txt
    test.txt
  ...
```

Each file contains one patient ID per line, sorted:

```
TCGA-AO-A03M
TCGA-AO-A0J8
TCGA-BH-A0BG
...
```

### Using the Splits

After running, point your YAML config at the desired fold:

```yaml
data:
  pipeline: data/configs/modeling/multimodal/preprocessing/tcga_brca_cbioportal_stage.py
  splits_dir: data/configs/modeling/multimodal/splits/stage/kfold/fold_0
```

### Error Checking

The command raises an error if any patient ID appears in both `train.txt` and `test.txt` within the same fold. This check runs before files are written, so a failed run leaves no partial output for the affected fold.

### Notes

- Patient IDs are taken from the **intersection** of all three modalities: clinical (cBioPortal), gene expression (cBioPortal), and imaging (TCIA directory scan). Only patients present in all three are eligible.
- Patients missing a valid label after the label transform are excluded.
- The `--stratified` flag is recommended when class counts are unequal (e.g., AJCC stage has many Stage II patients).
