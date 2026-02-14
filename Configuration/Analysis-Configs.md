# Analysis Configuration

This document describes the JSON configuration format for statistical analyses (GLM, network, PCA).

## Overview

Analysis configurations control the R-based statistical modules. Configuration files are located in `config/3-statistics/data_analysis/`.

All analysis configs share common sections (`general`, `simulation`, `network`, `figure`) and add module-specific sections.

## Path Resolution

Paths in configuration files follow these conventions:

- **No prefix**: Relative to `BASE_DATA_DIR` argument
- **`./` prefix**: Relative to current working directory

## Common Sections

### General

```json
{
  "general": {
    "paths": {
      "fsaverage_template": "/opt/freesurfer/subjects/fsaverage"
    },
    "cortex_only": true,
    "statistic": "z_fdr",
    "inverse_log": false
  }
}
```

| Field | Description | Values |
|-------|-------------|--------|
| `cortex_only` | Restrict analysis to cortical parcels | Boolean |
| `statistic` | Output statistic type | `"z_fdr"`, `"z_raw"`, `"beta"` |
| `inverse_log` | Apply inverse log transform | Boolean |

### Simulation

Defines which simulation outputs to analyze:

```json
{
  "simulation": {
    "field": {
      "type": {"E.magn": "Magnitude"},
      "scale_factor": 2
    },
    "space_type": "fsaverage.fwhm10",
    "simulation_types": {
      "rect_5x7-F3-Fp2": "F3-Fp2 (R5x7)",
      "circ_1x1-F3-Fp2": "F3-Fp2 (C1)"
    },
    "exclusion": [],
    "paths": {
      "data": "data_analysis/fsaverage",
      "subjects": "./data/subject_ids.txt"
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `field.type` | Field component to analyze (key = file suffix, value = display name) |
| `field.scale_factor` | Multiply E-field values (e.g., 2 for 2mA stimulation). See note below |
| `space_type` | Template space and smoothing |
| `simulation_types` | Montage configs to include (key = directory name, value = display name) |
| `paths.data` | Location of per-subject fsaverage data (relative to BASE_DATA_DIR) |
| `paths.subjects` | Subject list file |

> **Note on scale factor linearity:** Linear scaling of the E-field is valid because SimNIBS solves the Laplace equation, which is linear with respect to the injected current. A simulation run at 1 mA can therefore be scaled to any other current intensity by simple multiplication. However, this linear relationship does **not** hold when anisotropic conductivity tensors are used or when a different (non-linear) solver is employed. In those cases, the simulation must be run with the actual intended current value.

### Network

Defines parcellation scheme:

```json
{
  "network": {
    "annotation_surface": "pial",
    "networks_to_plot_dist": ["Default", "Cont"],
    "atlas": "Schaefer2018_500Parcels_17Networks_order",
    "combine_same_nets": true,
    "paths": {
      "atlas": "data_analysis/schaefer2018/fsaverage/label",
      "mappings": "./config/3-statistics/network_mappings"
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `atlas` | Parcellation scheme name |
| `combine_same_nets` | Merge sub-networks (e.g., Default_A + Default_B into Default) |
| `networks_to_plot_dist` | Networks for detailed distribution plots |
| `paths.atlas` | Location of annotation files |
| `paths.mappings` | Directory containing network mapping JSONs |

## GLM Configuration

GLM-specific section added to the common sections:

```json
{
  "glm": {
    "regressors": {
      "thickness": "Cortical Thickness",
      "pial_lgi": "Local Gyrification Index",
      "sulc": "Sulcal Depth",
      "area": "Cortical Surface Area",
      "csf_thickness": "CSF Thickness",
      "skull_thickness": "Skull Thickness",
      "skin_thickness": "Skin Thickness"
    },
    "interactions": [
      ["thickness", "csf_thickness"],
      ["thickness", "area"],
      ["thickness", "sulc", "pial_lgi"],
      ["skull_thickness", "csf_thickness"],
      ["skin_thickness", "skull_thickness"]
    ],
    "extra_terms": [
      "(1 | network:parcel)",
      "(1 | network)"
    ],
    "z_threshold": 1.96,
    "z_scale_limit": 5,
    "paths": {
      "results": "data_analysis/pub_subj_map/statistical_maps"
    },
    "within": {
      "scale_vars": true,
      "paths": {
        "results": "data_analysis/pub_subj_map/statistical_maps/within"
      },
      "terms": [
        "thickness", "pial_lgi", "sulc", "area",
        "csf_thickness", "skull_thickness", "skin_thickness",
        "thickness:csf_thickness", "thickness:area",
        "thickness:sulc", "thickness:pial_lgi",
        "thickness:pial_lgi:sulc", "pial_lgi:sulc",
        "csf_thickness:skull_thickness",
        "skull_thickness:skin_thickness"
      ]
    }
  }
}
```

### GLM Options

| Field | Description |
|-------|-------------|
| `regressors` | Fixed effects (key = variable name, value = display name) |
| `interactions` | Interaction terms as arrays of variable names |
| `extra_terms` | Random effects in lme4 syntax |
| `z_threshold` | Significance threshold (1.96 for p<0.05) |
| `z_scale_limit` | Maximum z-value for color scale |
| `within.scale_vars` | Z-score standardize predictors |
| `within.terms` | Specific terms to extract from within-montage models |

## Network Mapping Files

Network mapping files in `config/3-statistics/network_mappings/` define network display names and exclusions:

```json
{
  "network_names_map": {
    "Cont": "Executive Control",
    "Default": "Default Mode",
    "DorsAttn": "Dorsal Attention",
    "SalVentAttn": "Ventral Attention",
    "SomMot": "Somato-Motor",
    "Vis": "Visual",
    "Limbic": "Limbic"
  },
  "exclusion": ["Background+FreeSurfer"]
}
```

Available mapping files:

| File | Description |
|------|-------------|
| `Schaefer2018_100Parcels_7Networks_order.json` | 100 parcels, 7 networks |
| `Schaefer2018_100Parcels_Kong2022_17Networks_order.json` | 100 parcels, 17 networks |
| `Schaefer2018_500Parcels_7Networks_order.json` | 500 parcels, 7 networks |
| `Yeo2011_7Networks.json` | Yeo 7-network parcellation |

## See Also

- [GLM Analysis](GLM-Analysis) - GLM module documentation
- [Network Analysis](Network-Analysis) - Network module documentation
- [PCA Analysis](PCA-Analysis) - PCA module documentation
- [Simulation Settings](Simulation-Settings) - Simulation configuration
