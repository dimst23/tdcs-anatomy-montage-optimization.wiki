# Maintainers Guide

This guide provides in-depth technical documentation for developers maintaining or extending the tDCS anatomy-montage optimization pipeline.

## Architecture Overview

```mermaid
flowchart TB
    subgraph Languages["Technology Stack"]
        BASH["Bash<br/>Shell scripts"]
        PY["Python 3.11+<br/>Simulation"]
        R["R 4.0+<br/>Statistics"]
    end

    subgraph External["External Dependencies"]
        SIMNIBS["SimNIBS 4.0+"]
        FS["FreeSurfer 6.0+"]
    end

    subgraph Config["Configuration Layer"]
        JSON["JSON configs"]
        INI["INI settings"]
    end

    BASH --> SIMNIBS & FS
    PY --> SIMNIBS
    R --> FS
    JSON --> PY & R
    INI --> BASH
```

## Codebase Structure

### Directory Layout

```
tdcs-anatomy-montage-optimization/
├── src/
│   ├── 0-segmentation/          # Stage 0: Head modeling
│   │   ├── charm_run.sh         # Main wrapper script
│   │   └── settings/            # CHARM configuration
│   │       ├── settings_base.ini
│   │       └── atrophic/
│   │
│   ├── 2-analysis/              # Stage 2: Processing
│   │   ├── 0-fitting/           # Atlas registration
│   │   ├── 1-extraction/        # Feature extraction
│   │   ├── 2-conversion/        # Template projection
│   │   └── 3-simulation/        # E-field simulation
│   │       ├── main_sim.py      # Entry point
│   │       ├── models.py        # Pydantic models
│   │       └── utility_functions.py
│   │
│   ├── 3-statistics/            # Stage 3: Statistics
│   │   ├── common/              # Shared utilities
│   │   ├── glm/                 # Mixed-effects models
│   │   ├── networks/            # Parcellation analysis
│   │   ├── pca/                 # PCA analysis
│   │   └── other/               # Additional analyses
│   │
│   └── hpc/                     # HPC batch scripts
│
├── config/
│   ├── 3-simulation/            # Simulation configs
│   └── 3-statistics/            # Statistics configs
│       ├── data_analysis/
│       └── network_mappings/
│
├── data/                        # Population data
├── docs/                        # Documentation (wiki source)
└── assets/                      # Static resources
```

## Python Module: Simulation

### Entry Point: `main_sim.py`

```python
# Key workflow:
def main(m2m_path: Path, config_path: Path):
    settings = parse_settings(config_path)
    simulation_settings = SimulationSettings(**settings["simulation"])

    for electrode_pair in simulation_settings.electrodes:
        for electrode_type in get_electrode_types(electrode_pair):
            run_single_simulation(m2m_path, electrode_pair, electrode_type, simulation_settings)
```

### Data Models: `models.py`

Uses Pydantic v2 for type-safe configuration:

```python
class SimulationSettings(BaseModel):
    sim_type: EnumSimulationTypes
    cpus: int = Field(gt=0, le=os.cpu_count())
    fields: str                    # "eEjJ" for all outputs
    output_path: Path
    map_to_surface: bool
    map_to_fsaverage: bool
    tensor: Optional[TensorSettings] = None
    electrodes: list[list[ElectrodeDefinition]]
    electrode_settings: list[ElectrodeSettings]
```

### Adding New Electrode Types

1. Add to `ElectrodeSettings` in `models.py`:

```python
class ElectrodeSettings(BaseModel):
    type: str                      # e.g., "ring_4x1"
    shape: EnumElectrodeShapes     # "ellipse" or "rect"
    dimensions: list[float]        # [inner_d, outer_d] or [width, height]
    thickness: list[float]         # [electrode_thickness, gel_thickness]
```

2. Update simulation config JSON:

```json
{
  "electrode_settings": [
    {
      "type": "ring_4x1",
      "shape": "ellipse",
      "dimensions": [40, 100],
      "thickness": [1, 1]
    }
  ]
}
```

## R Module: Statistics

### Module Pattern

Each statistics module follows the same structure:

```
module/
├── main.r           # Entry point, argument parsing
├── packages.r       # Package dependencies
├── functions.r      # Module-specific functions
├── calculations.r   # Core computations
└── plots.r          # Visualization functions
```

### Common Utilities: `src/3-statistics/common/`

**settings_parser.r**:
```r
# Parse CLI arguments and JSON config
parse_cli_args <- function() {
  args <- commandArgs(trailingOnly = TRUE)
  # Validate and return parsed arguments
}

resolve_path <- function(path, base_dir) {
  # Handle "./" prefix for cwd-relative paths
  if (startsWith(path, "./")) {
    return(normalizePath(path))
  }
  return(file.path(base_dir, path))
}
```

### Adding a New Analysis Module

1. Create module directory:
```bash
mkdir -p src/3-statistics/my_analysis
```

2. Create required files following the pattern:

**packages.r**:
```r
# Load required packages
library(tidyverse)
library(lme4)
# ... add module-specific packages

# Source common utilities
source(file.path(dirname(sys.frame(1)$ofile), "..", "common", "packages.r"))
```

**main.r**:
```r
#!/usr/bin/env Rscript

# Source module files
script_dir <- dirname(sys.frame(1)$ofile)
source(file.path(script_dir, "packages.r"))
source(file.path(script_dir, "functions.r"))
source(file.path(script_dir, "calculations.r"))
source(file.path(script_dir, "plots.r"))

# Parse arguments
args <- parse_cli_args()

# Run analysis
results <- run_analysis(args)

# Save outputs
save_results(results, args$output_path)
```

## Configuration System

### JSON Schema

All configs follow this pattern:

```json
{
  "id": "unique_identifier",
  "general": {
    "paths": {...},
    "options": {...}
  },
  "module_specific": {
    "parameters": {...},
    "paths": {...}
  }
}
```

### Path Resolution Rules

| Path Format | Resolution |
|-------------|------------|
| `data/file.csv` | `BASE_DATA_DIR/data/file.csv` |
| `./data/file.csv` | `CWD/data/file.csv` |
| `/abs/path/file.csv` | `/abs/path/file.csv` |

### Adding Configuration Options

1. Update JSON schema (if using validation)
2. Update `settings_parser.r` to extract new options
3. Update relevant module to use new options
4. Document in [Analysis Configs](Configuration/Analysis-Configs.md)

## HPC Integration

### SLURM Array Job Pattern

```bash
#!/bin/bash
#SBATCH --job-name=tdcs_pipeline
#SBATCH --array=1-590%50
#SBATCH --time=04:00:00
#SBATCH --mem=8G
#SBATCH --cpus-per-task=4

# Get subject ID from array index
SUBJECT=$(sed -n "${SLURM_ARRAY_TASK_ID}p" subjects.txt)

# Run processing
./process_subject.sh $SUBJECT
```

### Adding New HPC Scripts

1. Create script in `src/hpc/`
2. Follow naming convention: `<task>_array.sh`
3. Include standard SLURM header
4. Source common environment setup
5. Document in `src/hpc/instructions.md`

## Testing

### Python Tests

```bash
# Run tests
poetry run pytest

# With coverage
poetry run pytest --cov=src
```

### R Tests

```r
# Using testthat
devtools::test()
```

### Integration Testing

```bash
# Test with single subject
./run_pipeline.sh --subject TEST001 --dry-run

# Validate outputs
./validate_outputs.sh TEST001
```

## Code Quality

### Python

```bash
# Format
poetry run black .

# Lint
poetry run flake8
poetry run pylint src/

# Type checking
poetry run mypy src/
```

### R

```r
# Lint
lintr::lint_package()

# Style
styler::style_pkg()
```

### Shell Scripts

```bash
# Check with shellcheck
shellcheck src/**/*.sh
```

## Common Maintenance Tasks

### Updating Dependencies

**Python**:
```bash
poetry update
poetry lock
```

**R**:
```r
renv::update()
renv::snapshot()
```

### Adding New Anatomical Features

1. **Extraction**: Add to `src/2-analysis/1-extraction/`
2. **Conversion**: Update `src/2-analysis/2-conversion/`
3. **Config**: Add to GLM regressors in JSON
4. **Statistics**: Update R modules to handle new variable

### Adding New Electrode Montages

1. Update `config/3-simulation/sim_settings_publication.json`
2. Add electrode type definitions if needed
3. Update display name mappings in statistics configs
4. Run simulations for all subjects
5. Re-run statistical analyses

### Updating Parcellation Atlases

1. Add annotation files to FreeSurfer subjects dir
2. Create network mapping JSON in `config/3-statistics/network_mappings/`
3. Update config files to reference new atlas
4. Test with subset of subjects

## Debugging

### Simulation Issues

```python
# Enable verbose output
import logging
logging.basicConfig(level=logging.DEBUG)

# Check mesh quality
from simnibs import mesh_io
mesh = mesh_io.read_msh("subject.msh")
print(mesh.elm.nr)  # Number of elements
```

### R Analysis Issues

```r
# Debug mode
options(error = recover)

# Verbose output
options(verbose = TRUE)

# Check data loading
str(loaded_data)
summary(loaded_data)
```

### Path Issues

```bash
# Check resolved paths
echo "BASE_DIR: $BASE_DATA_DIR"
ls -la "$BASE_DATA_DIR/data_analysis/"

# In R
cat("Resolved path:", resolve_path("data/file.csv", base_dir), "\n")
```

## Performance Optimization

### Python

- Use multiprocessing for independent simulations
- Profile with `cProfile`
- Consider `numba` for numerical bottlenecks

### R

- Use `data.table` for large datasets
- Parallelize with `future` and `furrr`
- Profile with `profvis`

### HPC

- Optimize array job sizes (balance queue time vs parallelism)
- Use appropriate memory requests
- Consider job dependencies for pipeline stages

## Documentation Maintenance

### Wiki Structure

```
docs/
├── Home.md                    # Landing page
├── Getting-Started.md         # Setup guide
├── Pipeline-Overview.md       # Architecture
├── Reproducing-Results.md     # Reproduction guide
├── Code-Reuse.md              # Researcher guide
├── Maintainers-Guide.md       # This document
├── Statistics/
│   ├── GLM-Analysis.md
│   ├── Network-Analysis.md
│   └── PCA-Analysis.md
├── Configuration/
│   ├── Simulation-Settings.md
│   └── Analysis-Configs.md
└── API/
    ├── Python-Modules.md
    └── R-Functions.md
```

### Documentation Standards

1. Use GitHub-flavored Markdown
2. Include mermaid diagrams for complex workflows
3. Provide code examples with syntax highlighting
4. Cross-reference related pages with `[Page Name](path/Page-Name.md)`
5. Keep API documentation synchronized with code

### Updating Documentation

1. Edit files in `docs/`
2. Test locally with a Markdown previewer
3. Push to main branch (auto-syncs with wiki)

## Release Process

1. Update version in `pyproject.toml`
2. Update `CHANGELOG.md`
3. Run full test suite
4. Create git tag
5. Push tag to trigger release workflow

```bash
# Tag release
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

## Contact

- **Primary maintainer**: Dimitrios Stoupis (@dimst23)
- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
