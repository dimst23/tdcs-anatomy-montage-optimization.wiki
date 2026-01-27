# Python Modules

API reference for Python modules in the tDCS pipeline.

## Overview

Python code is primarily located in `src/2-analysis/3-simulation/` and handles tDCS electric field simulations via SimNIBS.

## Modules

### `main_sim.py`

Main simulation entry point.

**Location**: `src/2-analysis/3-simulation/main_sim.py`

#### Functions

##### `run_simulation(m2m_path, config_path)`

Execute tDCS simulation for a single subject.

**Parameters:**
- `m2m_path` (str): Path to m2m_* directory from CHARM segmentation
- `config_path` (str): Path to JSON configuration file

**Returns:**
- `SimulationResult`: Object containing field outputs and metadata

**Example:**
```python
from main_sim import run_simulation

result = run_simulation(
    "/data/subjects/m2m_sub001",
    "config/3-simulation/sim_settings_publication.json"
)
```

---

### `models.py`

Pydantic data models for configuration and results.

**Location**: `src/2-analysis/3-simulation/models.py`

#### Classes

##### `SimulationConfig`

Configuration model for simulation parameters.

**Fields:**
- `montages` (List[Montage]): Electrode montage definitions
- `outputs` (OutputConfig): Output specifications
- `processing` (ProcessingConfig): Post-processing options

##### `Montage`

Single electrode montage definition.

**Fields:**
- `name` (str): Montage identifier
- `anode` (Electrode): Anode configuration
- `cathode` (Electrode): Cathode configuration

##### `Electrode`

Electrode specification.

**Fields:**
- `center` (str): Position in 10-20 system
- `size` (Tuple[float, float]): Dimensions in mm
- `current` (float): Current in mA

---

### `utility_functions.py`

Helper utilities for simulation pipeline.

**Location**: `src/2-analysis/3-simulation/utility_functions.py`

#### Functions

##### `load_config(path)`

Load and validate JSON configuration.

**Parameters:**
- `path` (str): Path to configuration file

**Returns:**
- `SimulationConfig`: Validated configuration object

##### `setup_session(m2m_path, montage)`

Initialize SimNIBS session for a montage.

**Parameters:**
- `m2m_path` (str): Path to m2m_* directory
- `montage` (Montage): Montage configuration

**Returns:**
- `simnibs.Session`: Configured SimNIBS session

## Dependencies

Key Python packages used:

| Package | Purpose |
|---------|---------|
| `simnibs` | Electric field simulation |
| `nibabel` | Neuroimaging file I/O |
| `numpy` | Numerical operations |
| `scipy` | Scientific computing |
| `pandas` | Data manipulation |
| `pyvista` | 3D visualization |
| `pydantic` | Data validation |

## Usage

```bash
# Run simulation
python src/2-analysis/3-simulation/main_sim.py \
    /path/to/m2m_subject \
    config/3-simulation/sim_settings_publication.json
```

## See Also

- [Simulation Settings](../Configuration/Simulation-Settings.md) - Simulation configuration
- [R Functions](R-Functions.md) - R function reference
