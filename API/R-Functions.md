# R Functions

API reference for R functions in the statistical analysis modules.

## Overview

R code is located in `src/3-statistics/` and handles all statistical analysis, visualization, and reporting.

## Common Utilities

**Location**: `src/3-statistics/common/`

### `settings_parser.r`

JSON configuration parsing with path resolution.

#### `parse_settings(json_path, base_dir)`

Parse JSON configuration file and resolve paths.

**Parameters:**
- `json_path` (character): Path to JSON configuration file
- `base_dir` (character): Base directory for path resolution (optional)

**Returns:**
- `list`: Parsed configuration with resolved paths

**Example:**
```r
source("common/settings_parser.r")
settings <- parse_settings("config/analysis.json", "/data/study/")
```

#### `parse_cli_args(min_args, max_args, arg_names)`

Parse and validate command-line arguments.

#### `resolve_path(base_dir, path)`

Resolve paths according to `./` prefix convention.

#### `read_subjects(subject_path)`

Read subject IDs from a text file.

#### `get_cortex_node_ids(fsaverage_path, hemisphere)`

Get cortical vertex indices from fsaverage template.

### `functions.r`

Shared utility functions.

#### `compress_pdf_file(pdf_path)`

Compress PDF files using Ghostscript.

#### `build_glm_equation(dep_variable, ...)`

Build lme4 formula string from regressors, interactions, and random effects.

#### `save_plot_multiple_formats(plot, filename, output_paths, ...)`

Save a ggplot to multiple output formats (PDF, PNG).

#### `extract_network_info(net_names, prefix)`

Parse network and sub-network names from parcellation labels.

---

## GLM Module

**Location**: `src/3-statistics/glm/`

### `calculations.r`

Core GLM computation functions.

#### `load_glm_subject_data(subjects, config, hemisphere, simulation_type)`

Load per-subject surface data for GLM analysis.

**Parameters:**
- `subjects` (character vector): Subject IDs
- `config` (list): Parsed configuration
- `hemisphere` (character): `"lh"` or `"rh"`
- `simulation_type` (character): Montage config name (e.g., `"rect_5x7-F3-Fp2"`)

#### `run_parallel_glm_analysis(glm_data_list, config, annotation, ...)`

Run mixed-effects models in parallel across vertices.

#### `combine_parallel_glm_results(results_list)`

Combine results from parallel GLM runs.

### `functions.r`

GLM-specific utility functions.

#### `calculate_subject_glm(subject_index, sub_data, regressors, ...)`

Fit mixed-effects model for a single subject/vertex.

#### `extract_glm_coefficients(glm_model)`

Extract coefficients and statistics from a fitted lmer model.

#### `rescale_glm_coefficients(glm_results, glm_data_list, valid_net_ids, ...)`

Rescale GLM coefficients back to original units.

#### `calculate_feature_importance(glm_results, hemispheres, glm_terms, ...)`

Compute relative importance of each predictor.

### `plots.r`

#### `create_feature_importance_heatmap(...)`

Generate heatmap of feature importance across montages.

#### `create_hierarchical_heatmap(z_mat, montage_meta, anno_colors, ...)`

Create hierarchically clustered heatmap of z-statistics.

---

## Network Module

**Location**: `src/3-statistics/networks/`

### `calculations.r`

Network-level computation functions.

#### `load_network_subject_data(subjects, config, simulation, hemisphere, ...)`

Load per-subject data aggregated at network level.

#### `load_network_node_subject_data(subjects, config, simulation, hemisphere, ...)`

Load per-subject data at parcel (node) level.

#### `run_network_statistical_tests(data_df_hist, ...)`

Run statistical tests comparing networks and montages.

### `functions.r`

Network-specific utility functions.

#### `load_network_mapping(mappings_path, atlas, combine_nets)`

Load network-to-parcel mapping from JSON configuration.

#### `create_node_list(annotation, network_selection, network_name_map)`

Create a list of nodes (parcels) with network assignments.

#### `calculate_network_stats(subject_data, annotation, region_labels, ...)`

Compute summary statistics per network.

#### `calculate_node_stats(subject_data, annotation, region_labels, ...)`

Compute summary statistics per parcel.

### `plots.r`

#### `create_network_boxplot(individual_df, ...)`

Generate box plots of E-field distribution per network.

#### `create_network_barplot(data_df, ...)`

Generate bar plots with error bars per network.

#### `add_network_annotations(plt, image_df, hemispheres, ...)`

Add brain surface annotation images to network plots.

---

## PCA Module

**Location**: `src/3-statistics/pca/`

### `calculations.r`

PCA computation functions.

#### `run_pca_analysis_pipeline(df_bvalues, age_df, gender_df, subjects)`

Execute the full PCA pipeline: demographic regression, residual computation, PCA decomposition.

#### `load_demographics_data(csv_path, subjects)`

Load and filter demographic data for PCA analysis.

#### `load_parcel_averages(parcel_averages_path)`

Load pre-computed parcel averages for correlation analysis.

#### `run_pca_correlation_analysis(pca_result, parcel_averages, ...)`

Compute correlations between PC scores and morphological features.

### `functions.r`

PCA-specific utility functions.

#### `calculate_demographic_residuals(df_full)`

Regress out age and gender effects from E-field data.

#### `prepare_pca_input(residual_summary, metric)`

Prepare the residual matrix for PCA decomposition.

#### `run_pca(input_matrix, center, scale)`

Execute PCA using `prcomp()`.

#### `save_pca_results(pca_result, output_dir, settings_id, n_components)`

Save PCA rotation, scores, variance, and centering parameters.

#### `calculate_pca_correlations(pca_scores, variable_data, ...)`

Compute Spearman correlations between PC scores and anatomical features.

### `plots.r`

#### `create_pca_biplot(pca_result, parcel_meta_clean, comp_1, comp_2, ...)`

Generate PCA biplot with network-colored parcels and montage loading vectors.

#### `create_scree_plot(pca_result, n_components, ...)`

Generate scree plot of variance explained.

#### `create_pca_correlation_heatmap(cor_results, pc_names, ...)`

Create heatmap of PC-morphology correlations.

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

- [GLM Analysis](GLM-Analysis) - GLM documentation
- [Network Analysis](Network-Analysis) - Network documentation
- [PCA Analysis](PCA-Analysis) - PCA documentation
- [Python Modules](Python-Modules) - Python reference
