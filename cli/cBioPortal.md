# `oncolearn cbioportal`

Commands for cBioPortal data (REST API).

```
oncolearn cbioportal <command>

Commands:
  download     Download cohorts from cBioPortal
```

---

## `oncolearn cbioportal download`

Download cancer study data from cBioPortal via the REST API.

### Usage

```bash
oncolearn cbioportal download (--cohorts CODES | --all | --list) [options]
```

### Arguments

| Flag | Description |
|------|-------------|
| `--cohorts CODES` | Comma-separated cohort codes (must match configs in `data/configs/cbioportal/`) |
| `--all` | Download all configured cohorts |
| `--list` | List configured cohorts (or search live API with `--search`) |
| `--search KEYWORD` | Search keyword for live cBioPortal API study discovery (used with `--list`) |
| `--cancer-type ID` | Filter cBioPortal studies by cancer type ID (e.g., `brca`) (used with `--list`) |
| `--output DIR` | Custom output directory |
| `--yes`, `-y` | Skip confirmation prompts |

### Examples

```bash
# Download BRCA cohort
oncolearn cbioportal download --cohorts BRCA

# List configured cohorts
oncolearn cbioportal download --list

# Search the live cBioPortal API for breast cancer studies
oncolearn cbioportal download --list --search breast --cancer-type brca

# Download all configured cohorts without confirmation
oncolearn cbioportal download --all --yes
```

---

## Cohort Configuration

cBioPortal cohorts are configured via YAML files in `data/configs/cbioportal/`. Each file follows this structure:

```yaml
cohort:
  name: TCGA Breast Invasive Carcinoma
  code: BRCA
  study_id: brca_tcga
  description: "TCGA BRCA cohort via cBioPortal REST API"
  default_output_subdir: TCGA-BRCA

datasets:
  - name: clinical
    description: "Patient clinical attributes"
    category: clinical
    type: clinical
    clinical_data_type: PATIENT   # PATIENT | SAMPLE
    attribute_ids: []             # empty = all attributes
    filename: TCGA-BRCA.clinical.tsv

  - name: mutations
    description: "Somatic mutations (MAF)"
    category: mutation
    type: mutations
    molecular_profile_id: brca_tcga_mutations
    sample_list_id: brca_tcga_all
    filename: TCGA-BRCA.mutations.tsv
```

### Dataset Types

| `type` | Description | Required Fields |
|--------|-------------|-----------------|
| `clinical` | Patient/sample clinical attributes | `clinical_data_type`, `attribute_ids` |
| `mutations` | Somatic mutation MAF records | `molecular_profile_id`, `sample_list_id` |
| `molecular` | Gene expression, CNA, methylation, etc. | `molecular_profile_id`, `sample_list_id` |
| `copy_number_segments` | Copy-number segments per sample | *(none extra)* |
| `structural_variants` | Structural variant records | `molecular_profile_id` |
| `generic_assay` | Phosphoproteomics, ancestry, etc. | `molecular_profile_id`, `sample_list_id` |

### Adding a New Cohort

1. Create `data/configs/cbioportal/<cohort>.yaml` following the structure above.
2. Find the `study_id` using the live search: `oncolearn cbioportal download --list --search <keyword>`
3. No Python code changes needed — the builder picks up new YAML files automatically.

See the [cBioPortal API](../api/cBioPortal-API) for the underlying Python API.
