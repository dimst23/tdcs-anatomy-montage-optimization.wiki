# GLM Analysis

The GLM (Generalized Linear Model) module performs mixed-effects regression analysis to model relationships between anatomical features and tDCS-induced electric fields.

## Overview

**Location**: `src/3-statistics/glm/`

This module uses linear mixed-effects models (via `lme4`) to analyze how anatomical variability predicts electric field distribution across subjects and brain parcels.

## Scientific Background

The GLM analysis examines the relationship:

```
E_field ~ Anatomical_Features + (Random_Effects)
```

Where:
- **E_field**: Electric field magnitude (V/m) or normal component
- **Anatomical_Features**: Cortical/tissue morphology measures
- **Random_Effects**: Account for nested structure (parcels within networks)

### Model Specification

The full model includes:

```r
E_magn ~ thickness + pial_lgi + sulc + area +
         csf_thickness + skull_thickness + skin_thickness +
         thickness:csf_thickness +
         thickness:area +
         thickness:sulc:pial_lgi +
         skull_thickness:csf_thickness +
         skin_thickness:skull_thickness +
         (1 | network) + (1 | network:parcel)
```

### Anatomical Predictors

| Predictor | Description | Biophysical Interpretation |
|-----------|-------------|---------------------------|
| `thickness` | Cortical thickness (mm) | Gray matter volume, neural target proximity |
| `pial_lgi` | Local gyrification index | Cortical folding complexity |
| `sulc` | Sulcal depth (mm) | Electrode-cortex distance in folds |
| `area` | Surface area (mm^2) | Regional cortical extent |
| `csf_thickness` | CSF layer thickness (mm) | Current shunting through CSF |
| `skull_thickness` | Skull thickness (mm) | Resistive barrier to current |
| `skin_thickness` | Scalp thickness (mm) | External tissue attenuation |

### Interaction Terms

| Interaction | Rationale |
|-------------|-----------|
| `thickness:csf_thickness` | CSF shunting modulated by cortical depth |
| `thickness:area` | Surface extent effect varies with thickness |
| `thickness:sulc:pial_lgi` | Three-way folding complexity interaction |
| `skull_thickness:csf_thickness` | Combined tissue barrier effects |
| `skin_thickness:skull_thickness` | Outer tissue layer interactions |

## Usage

```bash
cd src/3-statistics

Rscript glm/main.r <JSON_CONFIG> <BASE_DATA_DIR> <HEMISPHERE> <SIMULATION_TYPE> [within|across]
```

### Arguments

| Argument | Description | Example |
|----------|-------------|---------|
| `JSON_CONFIG` | Path to analysis configuration | `../config/3-statistics/data_analysis/glm_within/glm_analysis_within_Emagn.json` |
| `BASE_DATA_DIR` | Root directory containing subject data | `/data/tdcs_study/` |
| `HEMISPHERE` | Hemisphere to analyze | `lh` or `rh` |
| `SIMULATION_TYPE` | Montage configuration | `rect_5x7-F3-Fp2` |
| `[within\|across]` | Analysis scope | `within` (per-montage) or `across` (combined) |

### Example

```bash
# Within-montage analysis for F3-Fp2 rectangular, left hemisphere
Rscript glm/main.r \
  ../config/3-statistics/data_analysis/glm_within/glm_analysis_within_Emagn.json \
  /data/tdcs_study/ \
  lh \
  rect_5x7-F3-Fp2 \
  within
```

## Configuration

### Full Configuration Example

```json
{
  "id": "651dd11f",
  "general": {
    "paths": {
      "fsaverage_template": "/opt/freesurfer/subjects/fsaverage"
    },
    "cortex_only": true,
    "statistic": "z_fdr",
    "inverse_log": false
  },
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
      "terms": [
        "thickness", "pial_lgi", "sulc", "area",
        "csf_thickness", "skull_thickness", "skin_thickness",
        "thickness:csf_thickness", "thickness:area",
        "thickness:sulc", "thickness:pial_lgi",
        "thickness:pial_lgi:sulc",
        "pial_lgi:sulc",
        "csf_thickness:skull_thickness",
        "skull_thickness:skin_thickness"
      ]
    }
  }
}
```

### Configuration Options

| Section | Option | Description |
|---------|--------|-------------|
| `general.cortex_only` | Only include cortical parcels | Boolean |
| `general.statistic` | Output statistic type | `"z_fdr"`, `"z_raw"`, `"beta"` |
| `glm.regressors` | Fixed effects to include | Object mapping variable → display name |
| `glm.interactions` | Interaction terms | Array of variable arrays |
| `glm.extra_terms` | Random effects formulas | Array of lme4 syntax strings |
| `glm.z_threshold` | Significance threshold | Numeric (1.96 for p<0.05) |
| `glm.within.scale_vars` | Z-score predictors | Boolean |

## Output

### Statistical Maps

Z-statistic brain maps saved as FreeSurfer MGH files:

```
data_analysis/pub_subj_map/statistical_maps/within/
├── z_fdr_thickness_lh.mgh
├── z_fdr_csf_thickness_lh.mgh
├── z_fdr_thickness:csf_thickness_lh.mgh
└── ...
```

### Interpretation

| Z-value | Significance |
|---------|--------------|
| |z| > 1.96 | p < 0.05 |
| |z| > 2.58 | p < 0.01 |
| |z| > 3.29 | p < 0.001 |

Positive z: Higher anatomical value → Higher E-field
Negative z: Higher anatomical value → Lower E-field

### Summary Tables

```
results/glm_summary.csv
├── term
├── estimate
├── std_error
├── z_value
├── p_value
├── p_fdr
└── significant
```

## Key Findings

From the publication analysis (N=590):

| Predictor | Key Result |
|-----------|------------|
| CSF thickness | Strongest predictor (largest |z|) |
| Skull thickness | Strong negative association |
| Gyrification | Modulates field in folded regions |
| Cortical thickness | Positive association in most regions |

### Regional Variation

Effects vary by brain region:
- **Frontal cortex**: Strong CSF effects
- **Parietal cortex**: Gyrification dominates
- **Temporal cortex**: Skull thickness important

## Module Structure

```
src/3-statistics/glm/
├── main.r           # Entry point
├── packages.r       # Required packages
├── functions.r      # Utility functions
├── calculations.r   # Model fitting
└── plots.r          # Visualization
```

### Key Functions

| Function | File | Purpose |
|----------|------|---------|
| `fit_lmer()` | calculations.r | Fit mixed-effects model |
| `extract_z_stats()` | calculations.r | Extract z-statistics |
| `apply_fdr()` | calculations.r | FDR correction |
| `plot_brain_map()` | plots.r | Surface visualization |

## Troubleshooting

### Model Convergence

```r
# If model fails to converge, try:
control <- lmerControl(optimizer = "bobyqa", optCtrl = list(maxfun = 100000))
model <- lmer(formula, data, control = control)
```

### Memory Issues

```r
# Process hemispheres separately
# Or reduce parcel count (use Schaefer 100 instead of 500)
```

### Singular Fit Warning

Indicates random effects variance near zero:
```r
# Simplify random effects structure
# e.g., remove (1 | network:parcel) if not significant
```

## See Also

- [Network Analysis](Network-Analysis.md) - Parcellation-based analysis
- [PCA Analysis](PCA-Analysis.md) - Dimensionality reduction
- [Analysis Configs](../Configuration/Analysis-Configs.md) - Full configuration reference
- [Code Reuse](../Code-Reuse.md) - Adapting GLM for your research
