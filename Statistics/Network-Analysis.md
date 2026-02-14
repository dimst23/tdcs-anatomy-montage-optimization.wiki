# Network Analysis

The network analysis module performs parcellation-based analysis of E-field distributions across functional brain networks defined by established atlases.

## Overview

**Location**: `src/3-statistics/networks/`

This module aggregates vertex-level E-field data into parcels and networks defined by Schaefer, Yeo, or Kong atlases, enabling analysis of how tDCS affects different functional systems.

## Scientific Background

### Functional Networks

The analysis uses the Yeo/Schaefer 7-network parcellation:

| Network | Abbreviation | Function |
|---------|--------------|----------|
| Visual | Vis | Visual processing |
| Somatomotor | SomMot | Motor and sensory |
| Dorsal Attention | DorsAttn | Top-down attention |
| Ventral Attention | SalVentAttn | Salience detection |
| Limbic | Limbic | Emotion, memory |
| Frontoparietal | Cont | Executive control |
| Default Mode | Default | Self-referential processing |

### E-field Efficacy Threshold

A commonly cited threshold of **0.15 V/m** is used to indicate physiologically meaningful E-field magnitude. This threshold represents the minimum field strength thought to elicit neural effects.

## Usage

```bash
cd src/3-statistics

Rscript networks/main.r <JSON_CONFIG> <BASE_DATA_DIR> <SUBJECT_LIST_FILE> [network|node]
```

### Arguments

| Argument | Description | Example |
|----------|-------------|---------|
| `JSON_CONFIG` | Path to network analysis configuration | `../config/3-statistics/data_analysis/F3_network_analysis_schaefer_7_magnitude.json` |
| `BASE_DATA_DIR` | Root directory containing subject data | `/data/tdcs_study/` |
| `SUBJECT_LIST_FILE` | File listing subjects to include | `./data/subject_ids.txt` |
| `[network\|node]` | Analysis level | `network` (7/17 networks) or `node` (parcels) |

### Example

```bash
# Network-level analysis for F3 montages
Rscript networks/main.r \
  ../config/3-statistics/data_analysis/F3_network_analysis_schaefer_7_magnitude.json \
  /data/tdcs_study/ \
  ./data/subject_ids.txt \
  network

# Parcel-level (node) analysis
Rscript networks/main.r \
  ../config/3-statistics/data_analysis/F3_network_analysis_schaefer_7_magnitude.json \
  /data/tdcs_study/ \
  ./data/subject_ids.txt \
  node
```

## Supported Atlases

### Schaefer Atlas

| Resolution | Networks | File |
|------------|----------|------|
| 100 parcels | 7 | `Schaefer2018_100Parcels_7Networks_order` |
| 100 parcels | 17 | `Schaefer2018_100Parcels_Kong2022_17Networks_order` |
| 500 parcels | 7 | `Schaefer2018_500Parcels_7Networks_order` |
| 500 parcels | 17 | `Schaefer2018_500Parcels_17Networks_order` |

### Yeo Networks

| Type | Description |
|------|-------------|
| 7 Networks | Coarse functional parcellation |
| 17 Networks | Fine-grained subdivision |

## Configuration

### Example Configuration

```json
{
  "network": {
    "annotation_surface": "pial",
    "networks_to_plot_dist": ["Default", "Cont"],
    "atlas": "Schaefer2018_100Parcels_7Networks_order",
    "combine_same_nets": true,
    "paths": {
      "atlas": "data_analysis/schaefer2018/fsaverage/label",
      "mappings": "./config/3-statistics/network_mappings"
    }
  },
  "simulation": {
    "field": {"E.magn": "Magnitude"},
    "field_scale_factor": 2,
    "space_type": "fsaverage.fwhm10",
    "simulation_types": {
      "rect_5x7-F3-Fp2": "F3-Fp2 (R5x7)",
      "circ_1x1-F3-Fp2": "F3-Fp2 (C1)"
    },
    "paths": {
      "data": "data_analysis/fsaverage",
      "subjects": "./data/subject_ids.txt"
    }
  }
}
```

### Configuration Options

| Section | Option | Description |
|---------|--------|-------------|
| `network.atlas` | Parcellation scheme | Atlas name string |
| `network.combine_same_nets` | Merge sub-networks | Boolean (Default_A + Default_B → Default) |
| `network.networks_to_plot_dist` | Networks for detailed plots | Array of network names |
| `simulation.field_scale_factor` | Current scaling | Multiply E-field (e.g., 2 for 2mA) |

> **Note on scale factor linearity:** Linear scaling is valid because SimNIBS solves the Laplace equation, which is linear with respect to injected current. This does **not** hold when anisotropic conductivity tensors are used or with a non-linear solver. In those cases, run the simulation with the actual intended current value.

## Network Mappings

Network mapping files define display names for network abbreviations and exclusion rules:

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

Network assignment is derived from the Schaefer annotation file labels (e.g., `LH_Default_PFC_1` belongs to the `Default` network). The mapping file translates abbreviated network names to full display names.

## Output

### Network-Level Statistics

For each montage and network:

| Metric | Description |
|--------|-------------|
| `mean` | Mean E-field across parcels |
| `sd` | Standard deviation |
| `median` | Median E-field |
| `iqr` | Interquartile range |
| `above_threshold` | Proportion > 0.15 V/m |

### Box Plot Visualizations

Generated figures show E-field distribution per network:

```
publication/figures/
├── E.magn.fsaverage.fwhm10.Schaefer2018_100Parcels_7Networks_order.all_networks_across_subjects_boxplot.pdf
└── ...
```

Figure elements:
- Box: Median and IQR
- Whiskers: 1.5 x IQR
- Points: Individual data
- Dashed line: 0.15 V/m threshold
- Annotations: Network cortical area coverage

### Parcel-Level (Node) Analysis

When using `node` mode:

| Output | Description |
|--------|-------------|
| Per-parcel means | Average E-field per parcel |
| Within-network variability | How parcels vary within networks |
| Top/bottom parcels | Highest/lowest E-field regions |

## Key Findings

### F3-Based Montages

| Network | E-field Level |
|---------|---------------|
| Somatomotor | High |
| Frontoparietal | Moderate-High |
| Default Mode | Moderate |
| Visual | Low |

### P3-Based Montages

| Network | E-field Level |
|---------|---------------|
| Visual | High |
| Default Mode | Moderate-High |
| Somatomotor | Moderate |
| Frontoparietal | Moderate |

### Shape Effects

Electrode shape (rectangular vs. circular) has minimal impact on network-level E-field distribution. Electrode **placement** is the dominant factor.

## Module Structure

```
src/3-statistics/networks/
├── main.r           # Entry point
├── packages.r       # Required packages
├── functions.r      # Utility functions
├── calculations.r   # Network statistics
└── plots.r          # Visualization
```

### Key Functions

| Function | Purpose |
|----------|---------|
| `load_parcellation()` | Read atlas annotation files |
| `aggregate_to_networks()` | Average parcels within networks |
| `compute_network_stats()` | Calculate summary statistics |
| `plot_network_boxplot()` | Generate distribution plots |
| `statistical_tests()` | Between-network comparisons |

## Statistical Tests

### Within-Network Tests

Compare montages within each network:

```r
# Paired t-test or Wilcoxon for non-normal data
wilcox.test(E_field ~ montage, data = network_data, paired = TRUE)
```

### Between-Network Tests

Compare E-field across networks:

```r
# Kruskal-Wallis for non-parametric comparison
kruskal.test(E_field ~ network, data = montage_data)
```

### Hemisphere Comparison

Test left vs. right hemisphere differences:

```r
# Per-network hemisphere comparison
wilcox.test(E_field ~ hemisphere, data = network_data)
```

## Example Workflow

```bash
# 1. Run network analysis for all F3 montages
for config in config/3-statistics/data_analysis/F3_*.json; do
  Rscript networks/main.r $config /data ./data/subject_ids.txt network
done

# 2. Run parcel-level analysis
Rscript networks/main.r config.json /data ./data/subject_ids.txt node

# 3. Generate comparison figures
Rscript networks/plots.r results/
```

## Troubleshooting

### Missing Parcellation Files

```bash
# Check atlas files exist
ls $FREESURFER_HOME/subjects/fsaverage/label/lh.Schaefer*

# Or download from:
# https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation
```

### Network Name Mismatches

```r
# Debug: print available networks
annot <- freesurferformats::read.fs.annot("lh.Schaefer2018.annot")
unique(annot$colortable$struct_names)
```

### Hemisphere Imbalance

```r
# Ensure both hemispheres processed
# Check for missing lh.* or rh.* files in data directory
```

## See Also

- [GLM Analysis](GLM-Analysis) - Vertex-level regression
- [PCA Analysis](PCA-Analysis) - Dimensionality reduction
- [Code Reuse](Code-Reuse) - Adapting network analysis
- [Analysis Configs](Analysis-Configs) - Configuration reference
