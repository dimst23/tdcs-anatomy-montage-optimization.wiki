# R Functions

API reference for R functions in the statistical analysis modules.

## Overview

R code is located in `src/3-statistics/` and handles all statistical analysis, visualization, and reporting.

## Common Utilities

**Location**: `src/3-statistics/common/`

### `settings_parser.r`

JSON configuration parsing with path resolution.

#### `parse_settings(config_path, base_dir)`

Parse JSON configuration file and resolve paths.

**Parameters:**
- `config_path` (character): Path to JSON configuration file
- `base_dir` (character): Base directory for path resolution

**Returns:**
- `list`: Parsed configuration with resolved paths

**Example:**
```r
source("common/settings_parser.r")
settings <- parse_settings("config/analysis.json", "/data/study/")
```

### `functions.r`

Shared utility functions.

#### `compress_pdf(input_path, output_path)`

Compress PDF files using Ghostscript.

#### `setup_fsbrain()`

Initialize fsbrain visualization settings.

---

## GLM Module

**Location**: `src/3-statistics/glm/`

### `main.r`

Entry point for GLM analysis.

#### `run_glm_analysis(settings, hemisphere, sim_type, scope)`

Execute GLM analysis pipeline.

**Parameters:**
- `settings` (list): Parsed configuration
- `hemisphere` (character): "lh" or "rh"
- `sim_type` (character): "Emagn" or "Enorm"
- `scope` (character): "within" or "across"

### `model_fitting.r`

Model fitting functions.

#### `fit_vertex_lmer(data, formula, vertex_idx)`

Fit mixed-effects model at a single vertex.

**Parameters:**
- `data` (data.frame): Subject data
- `formula` (character): lme4 formula
- `vertex_idx` (integer): Vertex index

**Returns:**
- `lmerMod`: Fitted model object

#### `extract_coefficients(model, contrast)`

Extract coefficients and statistics from fitted model.

---

## Network Module

**Location**: `src/3-statistics/networks/`

### `main.r`

Entry point for network analysis (804 lines).

#### `run_network_analysis(settings, subjects, level)`

Execute network-level analysis.

**Parameters:**
- `settings` (list): Parsed configuration
- `subjects` (character vector): Subject IDs
- `level` (character): "network" or "node"

### `parcellation.r`

Atlas-based parcellation functions.

#### `load_atlas_labels(atlas_name, hemisphere)`

Load parcellation labels from atlas.

**Parameters:**
- `atlas_name` (character): Atlas identifier
- `hemisphere` (character): "lh" or "rh"

**Returns:**
- `integer vector`: Parcel labels per vertex

#### `aggregate_to_parcels(data, labels, fun)`

Aggregate vertex data to parcel level.

**Parameters:**
- `data` (numeric matrix): Vertex x subject data
- `labels` (integer vector): Parcel labels
- `fun` (function): Aggregation function (mean, median, etc.)

---

## PCA Module

**Location**: `src/3-statistics/pca/`

### `main.r`

Entry point for PCA analysis.

#### `run_pca_analysis(settings)`

Execute PCA on anatomical features.

### `pca_computation.r`

Core PCA functions.

#### `compute_pca(data, n_components, scale, center)`

Perform principal component analysis.

**Parameters:**
- `data` (data.frame): Feature matrix
- `n_components` (integer): Number of components
- `scale` (logical): Standardize features
- `center` (logical): Mean-center features

**Returns:**
- `prcomp`: PCA result object

#### `get_loadings(pca_result)`

Extract feature loadings matrix.

#### `get_scores(pca_result)`

Extract subject scores.

---

## Visualization Functions

### `plot_surface_stat(stat_map, hemisphere, colormap, range)`

Plot statistical map on fsaverage surface.

**Parameters:**
- `stat_map` (numeric vector): Vertex values
- `hemisphere` (character): "lh" or "rh"
- `colormap` (character): Color scheme
- `range` (numeric vector): Value range [min, max]

### `plot_network_heatmap(data, networks, metrics)`

Create network x metric heatmap.

### `plot_scree(pca_result)`

Generate scree plot of variance explained.

---

## Key Dependencies

| Package | Purpose |
|---------|---------|
| `lme4` | Mixed-effects models |
| `tidyverse` | Data manipulation |
| `ggplot2` | Plotting |
| `freesurferformats` | FreeSurfer file I/O |
| `fsbrain` | Brain visualization |
| `car` | ANOVA/regression utilities |
| `emmeans` | Estimated marginal means |

## See Also

- [GLM Analysis](../Statistics/GLM-Analysis.md) - GLM documentation
- [Network Analysis](../Statistics/Network-Analysis.md) - Network documentation
- [PCA Analysis](../Statistics/PCA-Analysis.md) - PCA documentation
- [Python Modules](Python-Modules.md) - Python reference
