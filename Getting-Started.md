# Getting Started

This guide walks you through setting up your environment to run the tDCS anatomy-montage optimization pipeline.

## Prerequisites

### External Software

Before installing the Python and R environments, ensure these external tools are installed:

#### SimNIBS 4.0+

SimNIBS handles head modeling and electric field simulation.

```bash
# Download from https://simnibs.github.io/simnibs/
# Follow platform-specific installation instructions

# Verify installation
simnibs_python --version
charm --help
```

**Important:** SimNIBS installs its own Python environment. The pipeline uses SimNIBS's Python for simulations.

#### FreeSurfer 6.0+

FreeSurfer provides cortical surface analysis tools.

```bash
# Download from https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall

# Set environment variables (add to ~/.bashrc or ~/.zshrc)
export FREESURFER_HOME=/path/to/freesurfer
export SUBJECTS_DIR=/path/to/your/subjects
source $FREESURFER_HOME/SetUpFreeSurfer.sh

# Verify installation
recon-all --version
mri_surf2surf --help
```

## Repository Setup

### Clone the Repository

```bash
git clone https://github.com/dimst23/tdcs-anatomy-montage-optimization.git
cd tdcs-anatomy-montage-optimization
```

### Python Environment

The pipeline uses [Poetry](https://python-poetry.org/) for Python dependency management.

```bash
# Install Poetry if needed
curl -sSL https://install.python-poetry.org | python3 -

# Install dependencies
poetry install

# Activate the environment
poetry shell

# Verify
python --version  # Should be 3.11+
```

#### Key Python Packages

| Package | Purpose |
|---------|---------|
| `numpy`, `scipy`, `pandas` | Numerical computing |
| `nibabel`, `meshio` | Neuroimaging I/O |
| `pydantic` | Configuration validation |
| `pyvista`, `matplotlib` | Visualization |

### R Environment

Statistical analyses require R 4.0+ with specific packages managed via `renv`.

```bash
cd src/3-statistics

# Open in RStudio (recommended)
open 3-statistics.Rproj

# Or from command line
R
```

In the R console:

```r
# Install renv if needed
install.packages("renv")

# Restore the locked environment
renv::restore()

# Verify key packages
library(lme4)
library(tidyverse)
library(freesurferformats)
```

#### Key R Packages

| Package | Purpose |
|---------|---------|
| `lme4` | Mixed-effects models |
| `tidyverse` | Data manipulation |
| `freesurferformats` | FreeSurfer file I/O |
| `fsbrain` | Brain visualization |
| `car`, `emmeans` | Statistical testing |

## Directory Structure Setup

Create the necessary data directories:

```bash
# From repository root
mkdir -p data_analysis/fsaverage
mkdir -p data_analysis/pub_subj_map/statistical_maps/{within,across}
mkdir -p publication/figures
mkdir -p simulations
```

## Environment Verification

Run this checklist to verify your setup:

```bash
# 1. SimNIBS
simnibs_python -c "import simnibs; print(simnibs.__version__)"

# 2. FreeSurfer
echo $FREESURFER_HOME
mri_info --version

# 3. Python environment
poetry run python -c "import numpy, nibabel, pydantic; print('Python OK')"

# 4. R environment (from src/3-statistics/)
Rscript -e "library(lme4); library(tidyverse); cat('R OK\n')"
```

## Quick Test

Test the pipeline with a minimal example:

### Test Simulation Configuration

```bash
# Validate the simulation config
poetry run python -c "
from src.analysis.simulation.models import SimulationSettings
import json

with open('config/3-simulation/sim_settings_publication.json') as f:
    config = json.load(f)

settings = SimulationSettings(**config['simulation'])
print(f'Loaded {len(settings.electrodes)} electrode montages')
print(f'Electrode shapes: {[e.type for e in settings.electrode_settings]}')
"
```

### Test R Statistics Setup

```bash
cd src/3-statistics
Rscript -e "
source('common/packages.r')
source('common/functions.r')
source('common/settings_parser.r')
cat('Statistics modules loaded successfully\n')
"
```

## Data Requirements

### For Full Pipeline Reproduction

You need:

1. **T1-weighted MRI** - ACPC-aligned MPRAGE/similar
2. **T2-weighted MRI** (optional) - Improves segmentation accuracy
3. **FreeSurfer output** - Completed `recon-all` for each subject

### For Statistics Only

If you only want to run statistical analyses on pre-computed data:

1. **Anatomical features** - Per-subject FSAverage-space `.mgh` files
2. **E-field maps** - SimNIBS simulation outputs mapped to FSAverage
3. **Subject list** - Text file with subject IDs

The repository includes population-level statistics in `data/` for exploratory analysis without raw imaging data.

## Configuration Overview

### Simulation Settings

`config/3-simulation/sim_settings_publication.json`:

```json
{
  "simulation": {
    "cpus": 5,
    "fields": "eEjJ",
    "map_to_surface": true,
    "electrodes": [...],
    "electrode_settings": [...]
  }
}
```

### Statistics Settings

`config/3-statistics/data_analysis/glm_within/glm_analysis_within_Emagn.json`:

```json
{
  "general": {
    "cortex_only": true,
    "statistic": "z_fdr"
  },
  "glm": {
    "regressors": {
      "thickness": "Cortical Thickness",
      "csf_thickness": "CSF Thickness"
    },
    "interactions": [["thickness", "csf_thickness"]],
    "z_threshold": 1.96
  }
}
```

See [Simulation Settings](Configuration/Simulation-Settings.md) and [Analysis Configs](Configuration/Analysis-Configs.md) for detailed documentation.

## HPC Setup (Optional)

For large-scale processing on SLURM clusters:

```bash
# Edit paths in HPC scripts
vim src/hpc/charm_array.sh
vim src/hpc/simulation_array.sh

# Typical modifications needed:
# - SUBJECTS_DIR path
# - Output directory
# - Module loads for your cluster
# - Account/partition settings
```

Example SLURM header:

```bash
#SBATCH --job-name=tdcs_sim
#SBATCH --array=1-590%50
#SBATCH --time=04:00:00
#SBATCH --mem=8G
#SBATCH --cpus-per-task=4
```

## Troubleshooting

### SimNIBS Issues

**Problem:** `charm: command not found`

```bash
# Ensure SimNIBS bin is in PATH
export PATH=$PATH:/path/to/simnibs/bin
```

### FreeSurfer Issues

**Problem:** `FREESURFER_HOME not set`

```bash
# Add to shell config
echo 'export FREESURFER_HOME=/path/to/freesurfer' >> ~/.bashrc
echo 'source $FREESURFER_HOME/SetUpFreeSurfer.sh' >> ~/.bashrc
source ~/.bashrc
```

### R Package Issues

**Problem:** Package installation fails

```r
# Try installing from source
install.packages("package_name", type = "source")

# For freesurferformats specifically
install.packages("freesurferformats", repos = "https://cloud.r-project.org")
```

### Python Issues

**Problem:** Poetry environment conflicts

```bash
# Remove and recreate
rm -rf .venv
poetry env remove python
poetry install
```

## Next Steps

- [Reproducing Results](Reproducing-Results.md) - Run the complete analysis pipeline
- [Code Reuse](Code-Reuse.md) - Extract components for your own research
- [Pipeline Overview](Pipeline-Overview.md) - Understand the architecture in detail
