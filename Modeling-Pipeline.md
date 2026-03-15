# Pipeline DSL

OncoLearn uses a Python-based DSL to declare how data is loaded, joined, and transformed for each experiment. A pipeline file is a plain `.py` file that the trainer imports at startup — there is no separate YAML parsing layer for data.

A pipeline file exposes a single `dataset` variable of type `Dataset`. The trainer reads the modalities from it and builds one `DataModule` per modality.

---

## Quick Example

```python
# data/configs/modeling/multimodal/preprocessing/my_pipeline.py
from oncolearn.data.pipeline import DataSource, Load, TabularModality, Dataset

src = DataSource(
    config="xenabrowser",
    base_dir="data/sources/xenabrowser/TCGA-BRCA",
)

gene = TabularModality(
    name="oncolearn.modality.gene",
    pipeline=Load("TCGA-BRCA.mirna.tsv", source=src),
)

dataset = Dataset(modalities=[gene])
```

Point a YAML config at it:

```yaml
data:
  pipeline: data/configs/modeling/multimodal/preprocessing/my_pipeline.py
  splits_dir: null
```

---

## DSL Nodes

### `DataSource`

Identifies a data source (reader type + root directory).

| Field | Default | Description |
|-------|---------|-------------|
| `config` | *(required)* | Path to a source config YAML, or a reader hint string (`"xenabrowser"` or `"cbioportal"`) |
| `base_dir` | *(required)* | Root directory where data files are stored |
| `reader` | `"auto"` | Reader to use: `"auto"` detects from `config` (`"cbioportal"` → `CbioPortalReader`, otherwise → `XenabrowserReader`) |

---

### `Load`

Leaf node — loads a single dataset and pushes it onto the execution stack.

| Field | Description |
|-------|-------------|
| `name` | Dataset name: a filename (e.g. `"TCGA-BRCA.mirna.tsv"`) for XenaBrowser, or a cBioPortal dataset key (e.g. `"clinical_patient"`, `"rna_seq_v2_mrna"`) |
| `source` | The `DataSource` that provides the reader |

---

### `Join`

Pops two DataFrames from the stack, merges them, and pushes the result.

| Field | Default | Description |
|-------|---------|-------------|
| `on` | `"patient_id"` | Column to join on |
| `how` | `"inner"` | pandas merge strategy: `"inner"`, `"left"`, `"outer"` |

---

### `Sequence`

Executes a list of steps in order. Steps can be `Load`, `Join`, `Log2Normalization`, or nested `Sequence` nodes.

```python
from oncolearn.data.pipeline import Sequence, Load, Join, Log2Normalization

gene = TabularModality(
    name="oncolearn.modality.gene",
    pipeline=Sequence([
        Load("rna_seq_v2_mrna", source=src),
        Log2Normalization(),
    ]),
)
```

---

### `Log2Normalization`

Unary node — applies `log2(x + 1)` to all numeric columns (excluding `patient_id`). Useful for normalising raw RNA-seq RSEM count data.

| Field | Default | Description |
|-------|---------|-------------|
| `patient_id_col` | `"patient_id"` | Column to exclude from normalisation |

---

### `TabularModality`

Declares a tabular data modality. The trainer creates a `TabularDataModule` for it.

| Field | Default | Description |
|-------|---------|-------------|
| `name` | `""` | Dotted modality name used as the batch-routing key (e.g. `"oncolearn.modality.gene"`). Must match the `modality` field of the corresponding encoder in the YAML config. |
| `pipeline` | `None` | A `Load` or `Sequence` node that produces the modality's DataFrame |
| `label_col` | `None` | Column containing raw label values. Renamed to `"label"` after `label_transform` is applied. |
| `label_transform` | `None` | Callable applied element-wise to `label_col`. Should return `int` or `None` (rows with `None` are dropped). |
| `patient_id_col` | `"patient_id"` | Column name for patient identifiers |

> **Note:** `Modality` is an alias for `TabularModality` and may be used interchangeably.

---

### `ImageModality`

Declares a DICOM imaging modality backed by the TCIA data on disk. The trainer creates an `ImageDataModule` for it — no pipeline executor runs for image data.

| Field | Default | Description |
|-------|---------|-------------|
| `name` | `"oncolearn.modality.image"` | Batch-routing key; must match the `modality` of the image encoder |
| `base_dir` | `"data/tcia"` | Root directory containing TCIA cohort subdirectories |
| `cohort_code` | `"BRCA"` | TCIA cohort code |
| `n_slices` | `5` | Number of slices to uniformly sample per MRI series |
| `prefer_mr` | `True` | Prefer MR series over MG (mammography) when both are available |

---

### `Dataset`

Top-level descriptor that the trainer reads.

| Field | Default | Description |
|-------|---------|-------------|
| `modalities` | *(required)* | Ordered list of `TabularModality` / `ImageModality` nodes |
| `name` | `""` | Optional dataset registry name. When non-empty, the trainer looks up the dataset class via the registry instead of using the default `MultimodalDataModule`. |
| `join_on` | `"patient_id"` | Column used to align patients across modalities |
| `join_strategy` | `"inner"` | Cross-modality join: `"inner"` (patients present in all modalities) or `"left"` |

---

## Built-in Transforms

Transforms live in `oncolearn.data.pipeline.transforms`.

| Transform | Description |
|-----------|-------------|
| `map_ajcc_stage` | Maps AJCC stage strings (`"Stage I"` → `0`, …, `"Stage IV"` → `3`); returns `None` for unknown/missing values |
| `make_subtype_transform(mapping)` | Factory that returns a transform mapping subtype strings to integers using `mapping` |

### Example: PAM50 subtype transform

```python
from oncolearn.data.pipeline.transforms import make_subtype_transform

_PAM50 = {
    "BRCA_Basal": 0, "BRCA_Her2": 1,
    "BRCA_LumA": 2, "BRCA_LumB": 3, "BRCA_Normal": 4,
}
label_transform = make_subtype_transform(_PAM50)
```

---

## Bundled Pipeline Files

| File | Data source | Modalities | Labels |
|------|-------------|------------|--------|
| `preprocessing/tcga_brca_xenabrowser.py` | XenaBrowser | clinical, gene (miRNA), image | AJCC stage |
| `preprocessing/tcga_brca_cbioportal.py` | cBioPortal (Firehose Legacy) | clinical, gene (mRNA), CNV, protein, image | AJCC stage |
| `preprocessing/tcga_brca_cbioportal_stage.py` | cBioPortal (Firehose Legacy + Pan-Can) | clinical, gene (mRNA), image | AJCC stage |
| `preprocessing/tcga_brca_cbioportal_pam50.py` | cBioPortal (Firehose Legacy + Pan-Can) | clinical, gene (mRNA), image | PAM50 subtype |

All files are under `data/configs/modeling/multimodal/`.

---

## Writing a Custom Pipeline

1. Create a `.py` file anywhere reachable by the trainer.
2. Import from `oncolearn.data.pipeline`.
3. Define a `dataset` variable at module scope.

```python
from oncolearn.data.pipeline import DataSource, Load, Sequence, TabularModality, ImageModality, Dataset, Log2Normalization
from oncolearn.data.pipeline.transforms import map_ajcc_stage

cbio = DataSource(
    config="data/configs/sources/cbioportal/brca_tcga.yaml",
    base_dir="data/sources/cbioportal",
)

clinical = TabularModality(
    name="oncolearn.modality.clinical",
    pipeline=Load("clinical_patient", source=cbio),
    label_col="AJCC_PATHOLOGIC_TUMOR_STAGE",
    label_transform=map_ajcc_stage,
)

gene = TabularModality(
    name="oncolearn.modality.gene",
    pipeline=Sequence([
        Load("rna_seq_v2_mrna", source=cbio),
        Log2Normalization(),
    ]),
)

image = ImageModality(base_dir="data/sources/tcia", cohort_code="BRCA", n_slices=5)

dataset = Dataset(modalities=[clinical, gene, image])
```

4. Reference the file in your YAML config:

```yaml
data:
  pipeline: path/to/my_pipeline.py
  splits_dir: null
```

---

## How the Executor Works

When the trainer calls `TabularDataModule.setup()`:

1. A reader is created from the `DataSource` (`CbioPortalReader` or `XenabrowserReader`).
2. The pipeline node is walked in depth-first order.
3. `Load` nodes push DataFrames onto a stack.
4. `Join` / `Log2Normalization` nodes pop and transform.
5. The final item on the stack is the modality's DataFrame.
6. Label transform is applied; rows with `None` labels are dropped.
7. The DataFrame is split into train / val / test according to `splits_dir` (or a random split if `splits_dir` is `null`).
