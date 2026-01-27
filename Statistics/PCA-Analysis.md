# PCA Analysis

The PCA (Principal Component Analysis) module performs dimensionality reduction on parcel-wise E-field data to identify the dominant patterns of variability across subjects and electrode montages.

## Overview

**Location**: `src/3-statistics/pca/`

This module extracts principal components from E-field distributions after controlling for demographic effects, revealing how anatomical features drive inter-individual variability in tDCS outcomes.

## Scientific Background

### Methodology

1. **Demographic regression**: Remove age and gender effects from parcel-wise E-field data
2. **Residual averaging**: Average residuals across subjects for each parcel-montage combination
3. **PCA decomposition**: Extract principal components from the residual matrix
4. **Correlation analysis**: Relate PC scores to anatomical features

### Key Findings (N=590)

| Component | Variance | Primary Driver |
|-----------|----------|----------------|
| PC1 | 80.1% | Tissue thickness (CSF, skull, cortex) |
| PC2 | 8.4% | Cortical folding (gyrification, sulcal depth) |
| PC3 | 7.3% | Electrode montage effects |
| **Total** | **95.9%** | - |

### Biological Interpretation

- **PC1**: Captures variability in current penetration through tissue layers
- **PC2**: Reflects geometric complexity effects on current pathways
- **PC3**: Represents montage-specific spatial patterns independent of anatomy

## Usage

```bash
cd src/3-statistics

Rscript pca/main.r <JSON_CONFIG> <BASE_DATA_DIR>
```

### Arguments

| Argument | Description | Example |
|----------|-------------|---------|
| `JSON_CONFIG` | Path to PCA configuration | `../config/3-statistics/data_analysis/pca_config.json` |
| `BASE_DATA_DIR` | Root directory containing subject data | `/data/tdcs_study/` |

## PCA Model Parameters

For researchers wishing to project new data into the PCA space, here are the transformation parameters:

### Rotation Matrix (Loadings)

| Montage | PC1 | PC2 | PC3 |
|---------|-----|-----|-----|
| F3-Fp2 (R5x7) | -0.2949 | -0.1611 | 0.2915 |
| F3-F4 (R5x7) | -0.2948 | -0.2838 | 0.0529 |
| F3-Fp2 (C1) | -0.2931 | -0.1551 | 0.3016 |
| F3-F4 (C1) | -0.2952 | -0.2753 | 0.0572 |
| F3-Fp2 (C5) | -0.2953 | -0.1639 | 0.2960 |
| F3-F4 (C5) | -0.2967 | -0.2835 | 0.0504 |
| P3-Fp2 (R5x7) | -0.2746 | 0.4954 | 0.1204 |
| P3-P4 (R5x7) | -0.2863 | -0.0083 | -0.4755 |
| P3-Fp2 (C1) | -0.2814 | 0.4605 | 0.1176 |
| P3-P4 (C1) | -0.2851 | -0.0113 | -0.4798 |
| P3-Fp2 (C5) | -0.2792 | 0.4782 | 0.1233 |
| P3-P4 (C5) | -0.2865 | -0.0109 | -0.4775 |

### Centering and Scaling

| Montage | Center (mu) | Scale (sigma) |
|---------|-------------|---------------|
| F3-Fp2 (R5x7) | 0.8404 | 0.2826 |
| F3-F4 (R5x7) | 0.8230 | 0.2944 |
| F3-Fp2 (C1) | 0.8419 | 0.2805 |
| F3-F4 (C1) | 0.8224 | 0.2881 |
| P3-Fp2 (R5x7) | 0.9368 | 0.2745 |
| P3-P4 (R5x7) | 0.8062 | 0.2866 |

### Projecting New Data

To project a new subject's data into the PCA space:

```r
# 1. Regress out demographic effects
residuals <- lm(E_field ~ age_group + gender, data = subject_data)$residuals

# 2. Average residuals per montage
X_residual <- tapply(residuals, montage, mean)

# 3. Standardize
X_std <- (X_residual - center) / scale

# 4. Project onto PCs
PC1 <- sum(X_std * rotation[, 1])
PC2 <- sum(X_std * rotation[, 2])
PC3 <- sum(X_std * rotation[, 3])
```

## PCA-Morphology Correlation Analysis

### Standalone Tool: `subject_correlations.r`

Quantifies relationships between PC scores and anatomical features using Spearman correlation.

```bash
Rscript subject_correlations.r \
  --pca pca_loadings.csv \
  --input morphology_data.csv \
  --type 1 \
  --output correlations.csv
```

### Arguments

| Argument | Description |
|----------|-------------|
| `--pca` | Path to PCA loadings CSV (parcel, PC1, PC2, PC3, ...) |
| `--input` | Path to morphology data CSV |
| `--type` | `1` = population (long format), `2` = individual (wide format) |
| `--output` | Output file path (optional) |
| `--no-correction` | Disable FDR correction |

### Input Formats

**Type 1: Population (Long Format)**
```csv
parcel,variable,mean,std
LH_Default_PFC_1,cortical_thickness,2.45,0.23
LH_Default_PFC_1,csf_thickness,12.34,2.11
```

**Type 2: Individual (Wide Format)**
```csv
parcel,cortical_thickness,csf_thickness,skull_thickness
LH_Default_PFC_1,2.45,12.34,5.67
```

### Output

```csv
pc,variable,rho,p_value,p_adj,n_parcels,significance
PC1,csf_thickness,0.25,0.000,0.000,500,***
PC1,skull_thickness,0.19,0.000,0.000,500,***
PC1,cortical_thickness,0.24,0.000,0.000,500,***
PC2,pial_lgi,-0.12,0.010,0.020,500,*
PC2,csf_thickness,0.32,0.000,0.000,500,***
```

### Interpretation

| rho | Strength |
|-----|----------|
| 0.5+ | Strong |
| 0.3-0.5 | Moderate |
| 0.1-0.3 | Weak |
| <0.1 | Negligible |

**Significance codes**: *** p<0.001, ** p<0.01, * p<0.05

## Configuration

```json
{
  "pca": {
    "n_components": 3,
    "scale": true,
    "demographic_covariates": ["age_group", "gender"],
    "montages": [
      "rect_5x7-F3-Fp2", "rect_5x7-F3-F4",
      "circ_1x1-F3-Fp2", "circ_1x1-F3-F4",
      "rect_5x7-P3-Fp2", "rect_5x7-P3-P4"
    ]
  }
}
```

## Output Files

| File | Description |
|------|-------------|
| `pca_loadings.csv` | Parcel-level PC scores |
| `pca_rotation.csv` | Rotation matrix (loadings) |
| `pca_variance.csv` | Variance explained |
| `pca_center_scale.csv` | Standardization parameters |
| `pc_morphology_correlations.csv` | PC-anatomy correlations |

## Visualizations

### PCA Biplot

Shows parcel clustering and montage loading vectors:

```mermaid
graph LR
    subgraph "PC Space"
        PC1["PC1 (80.1%)"]
        PC2["PC2 (8.4%)"]
        PC3["PC3 (7.3%)"]
    end

    subgraph "Network Groups"
        HOC["Higher-Order Cognition"]
        ATT["Attention & Salience"]
        EMS["Emotion & Sensorimotor"]
        VIS["Visual Processing"]
    end
```

Network groupings for visualization:
- **Higher-Order Cognition**: Control + Default Mode
- **Attention & Salience**: Dorsal Attention + Ventral Attention
- **Emotion & Sensorimotor**: Limbic + Temporal-Parietal + Somatomotor
- **Visual Processing**: Central Visual + Peripheral Visual

## Module Structure

```
src/3-statistics/pca/
├── main.r           # Entry point
├── packages.r       # Required packages
├── functions.r      # Utility functions
├── calculations.r   # PCA computation
└── plots.r          # Visualization

Root:
└── subject_correlations.r  # Standalone correlation tool
```

## Provided Data

The repository includes pre-computed PCA results:

| File | Description |
|------|-------------|
| `data/pca_results_pc1-3.csv` | PC loadings per parcel |
| `data/parcel_stats_total.*.csv` | Population morphology data |

## Example Workflow

```bash
# 1. Run PCA on E-field data
Rscript pca/main.r config.json /data

# 2. Correlate with anatomy
Rscript subject_correlations.r \
  --pca results/pca_loadings.csv \
  --input data/parcel_stats_total.csv \
  --type 1 \
  --output results/pc_correlations.csv

# 3. Visualize results
Rscript pca/plots.r results/
```

## Troubleshooting

### Too Few Components

```r
# Check variance explained
summary(pca_result)
# If first 3 PCs explain <90%, consider more components
```

### Inconsistent Parcel Names

```r
# Ensure matching parcellation scheme
# Check: annot files, JSON mappings, data files
```

### Missing Demographics

```r
# If age/gender not available, skip demographic regression
# Note: results will include demographic variance
```

## See Also

- [GLM Analysis](GLM-Analysis.md) - Regression modeling
- [Network Analysis](Network-Analysis.md) - Parcellation-based analysis
- [Code Reuse](../Code-Reuse.md) - Using PCA tools in your research
- [Reproducing Results](../Reproducing-Results.md) - Full reproduction guide
