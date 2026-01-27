# Code Reuse Guide

This guide helps researchers extract and adapt specific components of this pipeline for their own tDCS research projects.

## Quick Reference: What Can I Reuse?

| Component | Location | Use Case |
|-----------|----------|----------|
| Simulation wrapper | `src/2-analysis/3-simulation/` | Run tDCS simulations with custom montages |
| GLM analysis | `src/3-statistics/glm/` | Anatomy-field relationship modeling |
| Network analysis | `src/3-statistics/networks/` | Parcellation-based E-field analysis |
| PCA correlation | `subject_correlations.r` | PC-morphology relationships |
| Tissue extraction | `src/2-analysis/1-extraction/` | Extract CSF/skull/skin thickness |
| Template projection | `src/2-analysis/2-conversion/` | Project to fsaverage space |

## Simulation Module

### Use Case: Custom Electrode Montages

The simulation module provides a clean interface to SimNIBS for running tDCS simulations.

#### Minimal Example

```python
# my_simulation.py
import json
from pathlib import Path
from src.analysis.simulation.models import SimulationSettings
from src.analysis.simulation.main_sim import run_simulation

# Load configuration
config = {
    "simulation": {
        "sim_type": "single",
        "cpus": 4,
        "fields": "eE",  # E-field only
        "output_path": "my_simulations/",
        "map_to_surface": True,
        "map_to_fsaverage": False,
        "electrodes": [
            [
                {"name": "C3", "type": "rect_5x7", "current": 1, "y_direction": "Cz"},
                {"name": "C4", "type": "rect_5x7", "current": -1, "y_direction": "Cz"}
            ]
        ],
        "electrode_settings": [
            {"type": "rect_5x7", "shape": "rect", "dimensions": [50, 70], "thickness": [1, 1]}
        ]
    }
}

settings = SimulationSettings(**config["simulation"])
run_simulation("/path/to/m2m_subject", settings)
```

#### Custom Montage Configuration

Create your own `sim_settings.json`:

```json
{
  "simulation": {
    "sim_type": "single",
    "cpus": 4,
    "fields": "eEjJ",
    "output_path": "simulations/",
    "map_to_surface": true,
    "map_to_fsaverage": true,
    "electrodes": [
      [
        {
          "name": "C3",
          "type": ["rect_5x7", "circ_1x1"],
          "current": 2.0,
          "y_direction": "Cz"
        },
        {
          "name": "Fp2",
          "type": ["rect_5x7", "circ_1x1"],
          "current": -1.0,
          "y_direction": "Fpz"
        },
        {
          "name": "P4",
          "type": ["rect_5x7", "circ_1x1"],
          "current": -1.0,
          "y_direction": "Pz"
        }
      ]
    ],
    "electrode_settings": [
      {"type": "rect_5x7", "shape": "rect", "dimensions": [50, 70], "thickness": [1, 1]},
      {"type": "circ_1x1", "shape": "ellipse", "dimensions": [10, 10], "thickness": [1, 1]}
    ]
  }
}
```

**Notes:**
- `type` can be a list to run multiple electrode shapes
- `current` in mA (positive = anode, negative = cathode)
- Multi-electrode montages: sum of currents should equal 0
- `y_direction`: EEG position for electrode orientation

#### Key Files

| File | Purpose |
|------|---------|
| [main_sim.py](src/2-analysis/3-simulation/main_sim.py) | Entry point, orchestrates simulation |
| [models.py](src/2-analysis/3-simulation/models.py) | Pydantic data models for validation |
| [utility_functions.py](src/2-analysis/3-simulation/utility_functions.py) | JSON parsing helpers |

## GLM Analysis Module

### Use Case: Anatomy-Field Relationship Modeling

The GLM module fits mixed-effects models relating anatomical features to E-field.

#### Standalone Usage

```r
# my_glm_analysis.r
source("src/3-statistics/common/packages.r")
source("src/3-statistics/common/functions.r")
source("src/3-statistics/glm/functions.r")
source("src/3-statistics/glm/calculations.r")

# Load your data
data <- read_csv("my_data.csv")

# Fit mixed-effects model
library(lme4)

model <- lmer(
  E_magn ~ thickness + csf_thickness + pial_lgi +
           thickness:csf_thickness +
           (1 | network) + (1 | network:parcel),
  data = data
)

# Extract coefficients
summary(model)
coef_table <- broom.mixed::tidy(model)
```

#### Custom Configuration

```json
{
  "glm": {
    "regressors": {
      "thickness": "Cortical Thickness",
      "my_custom_var": "My Custom Variable"
    },
    "interactions": [
      ["thickness", "my_custom_var"]
    ],
    "extra_terms": [
      "(1 | subject)",
      "(1 | region)"
    ],
    "z_threshold": 1.96
  }
}
```

#### Model Formula Construction

The GLM module automatically builds formulas from configuration:

```r
# From config to formula
build_glm_formula <- function(config) {
  regressors <- names(config$glm$regressors)
  interactions <- sapply(config$glm$interactions, function(x) paste(x, collapse = ":"))
  random_effects <- config$glm$extra_terms

  fixed <- paste(c(regressors, interactions), collapse = " + ")
  random <- paste(random_effects, collapse = " + ")

  as.formula(paste("E_magn ~", fixed, "+", random))
}
```

## Network Analysis Module

### Use Case: E-field Distribution Across Brain Networks

Analyze how E-field varies across functional networks (e.g., Default Mode, Frontoparietal).

#### Standalone Usage

```r
# my_network_analysis.r
source("src/3-statistics/common/packages.r")
source("src/3-statistics/networks/functions.r")

# Load parcellation
library(freesurferformats)
annot <- read.fs.annot("Schaefer2018_500Parcels_17Networks_order.annot")

# Load E-field data
efield_data <- read_csv("efield_per_parcel.csv")

# Compute network-level statistics
network_stats <- efield_data %>%
  group_by(network) %>%
  summarise(
    mean_efield = mean(E_magn),
    sd_efield = sd(E_magn),
    above_threshold = mean(E_magn > 0.15)
  )
```

#### Network Mappings

Use provided parcellation mappings:

```json
// config/3-statistics/network_mappings/Schaefer2018_500Parcels_17Networks_order.json
{
  "networks": {
    "Visual": ["VisCent", "VisPeri"],
    "SomMot": ["SomMotA", "SomMotB"],
    "DorsAttn": ["DorsAttnA", "DorsAttnB"],
    "SalVentAttn": ["SalVentAttnA", "SalVentAttnB"],
    "Limbic": ["Limbic"],
    "Control": ["ContA", "ContB", "ContC"],
    "Default": ["DefaultA", "DefaultB", "DefaultC"]
  }
}
```

## PCA Correlation Tool

### Use Case: Relate PCA Components to Anatomy

The standalone `subject_correlations.r` script quantifies PC-morphology relationships.

#### Basic Usage

```bash
Rscript subject_correlations.r \
  --pca my_pca_loadings.csv \
  --input my_morphology_data.csv \
  --type 1 \
  --output correlations.csv
```

#### Input Format: PCA Loadings

```csv
parcel,PC1,PC2,PC3
LH_Default_PFC_1,0.234,-0.112,0.056
LH_Default_PFC_2,0.198,-0.089,0.034
...
```

#### Input Format: Morphology (Type 1 - Population)

```csv
parcel,variable,mean,std
LH_Default_PFC_1,cortical_thickness,2.45,0.23
LH_Default_PFC_1,csf_thickness,12.34,2.11
...
```

#### Input Format: Morphology (Type 2 - Individual)

```csv
parcel,cortical_thickness,csf_thickness,skull_thickness
LH_Default_PFC_1,2.45,12.34,5.67
LH_Default_PFC_2,2.51,11.98,5.82
...
```

#### Programmatic Usage

```r
# In R
source("subject_correlations.r")

# Run correlation analysis
results <- compute_correlations(
  pca_data = read_csv("pca_loadings.csv"),
  morph_data = read_csv("morphology.csv"),
  data_type = 1,  # population format
  apply_fdr = TRUE
)

# Filter significant
significant <- results %>%
  filter(p_adj < 0.05) %>%
  arrange(desc(abs(rho)))
```

## Tissue Thickness Extraction

### Use Case: Extract CSF/Skull/Skin Thickness from SimNIBS

```bash
# Extract tissue thicknesses from m2m directory
cd src/2-analysis/1-extraction
./3-0_simnibs_stats.sh SUBJECT_ID /path/to/m2m_SUBJECT_ID
```

#### Python Alternative

```python
import nibabel as nib
import numpy as np
from simnibs import mesh_io

# Load head mesh
mesh = mesh_io.read_msh("/path/to/m2m_subject/subject.msh")

# Extract tissue thicknesses programmatically
# (Uses SimNIBS tissue labeling convention)
csf_elements = mesh.elm.tag1 == 3  # CSF
skull_elements = mesh.elm.tag1 == 4  # Skull
skin_elements = mesh.elm.tag1 == 5  # Skin

# Compute regional thicknesses
# ... (see 3-0_simnibs_stats.sh for full implementation)
```

## Template Space Projection

### Use Case: Project Subject Data to FSAverage

```bash
# Project any surface metric to fsaverage
cd src/2-analysis/2-conversion

# FreeSurfer-native data
./2-1_fs_to_fsaverage.sh SUBJECT_ID 10  # 10mm FWHM smoothing

# SimNIBS-derived data
./2-2_simnibs_to_fsaverage.sh SUBJECT_ID 10
```

#### FreeSurfer Command (Manual)

```bash
mri_surf2surf \
  --srcsubject $SUBJECT \
  --srcsurfval thickness \
  --trgsubject fsaverage \
  --trgsurfval ${SUBJECT}.thickness.fsaverage.fwhm10.mgh \
  --hemi lh \
  --fwhm-trg 10
```

## Common Data Structures

### Parcellated Data Format

Most analyses use parcellated data in this format:

```csv
subject,parcel,hemisphere,network,thickness,csf_thickness,E_magn
SUB001,Default_PFC_1,lh,Default,2.45,12.34,0.182
SUB001,Default_PFC_2,lh,Default,2.51,11.98,0.175
...
```

### Surface Data (MGH/GII)

Surface-mapped data uses:
- `.mgh` - FreeSurfer format
- `.gii` - GIFTI format (SimNIBS default)

```python
# Read surface data
import nibabel as nib

# MGH format
mgh = nib.load("lh.thickness.fsaverage.mgh")
data = mgh.get_fdata().flatten()

# GIFTI format
gii = nib.load("E.magn.central.gii")
data = gii.darrays[0].data
```

## Integration Examples

### Example: Custom tDCS Optimization Study

```python
# 1. Define your montages
montages = [
    {"anode": "F3", "cathode": "Fp2"},
    {"anode": "F3", "cathode": "F4"},
    {"anode": "C3", "cathode": "C4"},  # Custom
]

# 2. Run simulations
for m in montages:
    config = create_simulation_config(m)
    run_simulation(m2m_path, config)

# 3. Extract to fsaverage
project_to_fsaverage(subjects, smoothing=10)

# 4. Run statistics
```

### Example: Age-Stratified Analysis

```r
# Load stratified population data
age_groups <- c("35-40", "40-45", "45-50", "50-55", "55-60", "60-65", "65-70", "70-75", "75-80")

results <- map_dfr(age_groups, function(age) {
  data <- read_csv(sprintf("data/parcel_stats/parcel_stats.*.age_%s.*.csv", age))

  # Run your analysis
  analyze_age_group(data) %>%
    mutate(age_group = age)
})

# Compare across ages
ggplot(results, aes(x = age_group, y = coefficient)) +
  geom_point() +
  geom_line(group = 1)
```

## Best Practices

### Configuration-Driven Design

Keep parameters in JSON configs rather than hardcoding:

```json
{
  "analysis": {
    "smoothing_fwhm": 10,
    "parcellation": "Schaefer2018_500Parcels_17Networks_order",
    "threshold": 0.15,
    "fdr_alpha": 0.05
  }
}
```

### Reproducibility

```r
# Set seed for reproducibility
set.seed(42)

# Document package versions
sessionInfo()

# Or use renv
renv::snapshot()
```

### Memory Management

```r
# For large datasets
library(data.table)
data <- fread("large_file.csv")

# Process in chunks
chunk_size <- 100
for (i in seq(1, nrow(data), chunk_size)) {
  chunk <- data[i:min(i + chunk_size - 1, nrow(data)), ]
  process_chunk(chunk)
}
```

## Troubleshooting

### Import Errors

```python
# Add to Python path if needed
import sys
sys.path.insert(0, "/path/to/tdcs-anatomy-montage-optimization")

from src.analysis.simulation.models import SimulationSettings
```

### R Package Conflicts

```r
# Explicit namespace
dplyr::select()  # not MASS::select()

# Or use conflicted package
library(conflicted)
conflict_prefer("select", "dplyr")
```

## Next Steps

- [GLM Analysis](Statistics/GLM-Analysis.md) - Detailed GLM methodology
- [Network Analysis](Statistics/Network-Analysis.md) - Network analysis details
- [Simulation Settings](Configuration/Simulation-Settings.md) - Full simulation options
- [Maintainers Guide](Maintainers-Guide.md) - For code contributors
