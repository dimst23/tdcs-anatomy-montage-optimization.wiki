# Analysis Configuration

This document describes the JSON configuration format for statistical analyses (GLM, network, PCA).

## Overview

Analysis configurations control the R-based statistical modules. Configuration files are located in `config/3-statistics/data_analysis/`.

## Path Resolution

Paths in configuration files follow these conventions:

- **No prefix**: Relative to `BASE_DATA_DIR` argument
- **`./` prefix**: Relative to current working directory

## GLM Configuration

### Example

```json
{
  "analysis": {
    "type": "glm",
    "scope": "within"
  },
  "data": {
    "dependent_variable": "Emagn",
    "regressors": [
      "cortical_thickness",
      "lgi",
      "csf_thickness",
      "skull_thickness"
    ],
    "covariates": ["age", "sex"]
  },
  "model": {
    "formula": "Emagn ~ thickness + lgi + (1|subject)",
    "interactions": ["age:thickness"],
    "random_effects": "(1|subject)"
  },
  "output": {
    "directory": "./results/glm/",
    "save_coefficients": true,
    "save_residuals": false
  }
}
```

### GLM Options

| Section | Field | Description |
|---------|-------|-------------|
| `analysis` | `type` | Analysis type (`"glm"`) |
| `analysis` | `scope` | `"within"` or `"across"` subjects |
| `data` | `dependent_variable` | Field output to model |
| `data` | `regressors` | Anatomical predictors |
| `data` | `covariates` | Demographic covariates |
| `model` | `formula` | lme4 formula syntax |
| `model` | `interactions` | Interaction terms |
| `model` | `random_effects` | Random effects structure |

## Network Configuration

### Example

```json
{
  "analysis": {
    "type": "network",
    "level": "network"
  },
  "parcellation": {
    "atlas": "schaefer",
    "n_parcels": 100,
    "n_networks": 7,
    "mapping_file": "config/3-statistics/network_mappings/schaefer_100_7.json"
  },
  "montage": {
    "name": "F3-Fp2",
    "field_component": "Emagn"
  },
  "metrics": {
    "aggregate": ["mean", "std", "max", "median"],
    "normalize": true
  },
  "output": {
    "directory": "./results/networks/",
    "format": "csv"
  }
}
```

### Network Options

| Section | Field | Description |
|---------|-------|-------------|
| `parcellation` | `atlas` | Atlas name (`"schaefer"`, `"yeo"`, `"kong"`) |
| `parcellation` | `n_parcels` | Number of parcels (100, 500) |
| `parcellation` | `n_networks` | Network resolution (7, 17) |
| `parcellation` | `mapping_file` | Path to parcel-network mapping |
| `montage` | `name` | Electrode montage identifier |
| `montage` | `field_component` | Field output type |
| `metrics` | `aggregate` | Summary statistics to compute |

## PCA Configuration

### Example

```json
{
  "analysis": {
    "type": "pca"
  },
  "features": {
    "anatomical": [
      "cortical_thickness",
      "lgi",
      "csf_thickness",
      "skull_thickness",
      "scalp_thickness",
      "surface_area"
    ],
    "scale": true,
    "center": true
  },
  "components": {
    "n_components": 5,
    "rotation": "varimax"
  },
  "output": {
    "directory": "./results/pca/",
    "save_loadings": true,
    "save_scores": true
  }
}
```

### PCA Options

| Section | Field | Description |
|---------|-------|-------------|
| `features` | `anatomical` | Features to include in PCA |
| `features` | `scale` | Standardize to unit variance |
| `features` | `center` | Mean-center features |
| `components` | `n_components` | Components to extract |
| `components` | `rotation` | Optional rotation method |

## Network Mapping Files

Mapping files define parcel-to-network assignments:

```json
{
  "atlas": "schaefer_100_7",
  "parcels": {
    "1": {"name": "LH_Vis_1", "network": "Visual"},
    "2": {"name": "LH_Vis_2", "network": "Visual"},
    "...": "..."
  },
  "networks": {
    "Visual": {"color": "#781286", "parcels": [1, 2, 3, ...]},
    "Somatomotor": {"color": "#4682B4", "parcels": [...]},
    "...": "..."
  }
}
```

## See Also

- [GLM Analysis](../Statistics/GLM-Analysis.md) - GLM module documentation
- [Network Analysis](../Statistics/Network-Analysis.md) - Network module documentation
- [PCA Analysis](../Statistics/PCA-Analysis.md) - PCA module documentation
- [Simulation Settings](Simulation-Settings.md) - Simulation configuration
