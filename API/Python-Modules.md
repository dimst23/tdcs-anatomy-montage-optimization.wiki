# Python Modules

API reference for Python modules in the tDCS pipeline.

## Overview

Python code is located in `src/2-analysis/3-simulation/` and handles tDCS electric field simulations via SimNIBS.

## Modules

### `main_sim.py`

Main simulation entry point.

**Location**: `src/2-analysis/3-simulation/main_sim.py`

#### Functions

##### `main(sim_settings, model_path)`

Build SimNIBS simulation sessions for all electrode configurations.

**Parameters:**
- `sim_settings` (SimulationSettings): Validated simulation settings
- `model_path` (Path): Path to m2m_* directory from CHARM segmentation

**Returns:**
- `list[sim_struct.SESSION]`: List of configured SimNIBS sessions

##### `convert_electrodes_to_simnibs(electrodes, electrode_settings)`

Convert pipeline electrode definitions to SimNIBS format.

**Parameters:**
- `electrodes` (list[ElectrodeDefinition]): Electrode definitions from config
- `electrode_settings` (list[ElectrodeSettings]): Physical electrode properties

**Returns:**
- `dict[str, list[dict]]`: Electrode groups keyed by electrode type

##### `is_existing_simulation(output_path)`

Check if a simulation result already exists (skips re-running).

**Parameters:**
- `output_path` (Path): Path to the simulation output folder

**Returns:**
- `bool`: Whether the simulation result exists

**CLI Usage:**

```bash
python src/2-analysis/3-simulation/main_sim.py \
    /path/to/m2m_subject \
    config/3-simulation/sim_settings_publication.json
```

---

### `models.py`

Pydantic v2 data models for configuration validation.

**Location**: `src/2-analysis/3-simulation/models.py`

#### Classes

##### `SimulationSettings`

Top-level simulation configuration.

**Fields:**
- `sim_type` (EnumSimulationTypes): Simulation type (`"single"`)
- `cpus` (int): Number of CPUs (default: system CPU count)
- `fields` (str): Field components to compute (e.g., `"eEjJ"`)
- `output_path` (Path): Output directory
- `open_in_gmsh` (bool): Open results in Gmsh (default: `False`)
- `map_to_surface` (bool): Map fields to cortical surface
- `map_to_fsaverage` (bool): Project fields to fsaverage template
- `tensor` (Optional[TensorSettings]): Anisotropic conductivity settings
- `electrodes` (list[list[ElectrodeDefinition]]): Electrode montage definitions
- `electrode_settings` (list[ElectrodeSettings]): Physical electrode properties

##### `ElectrodeDefinition`

Single electrode in a montage.

**Fields:**
- `centre` (str): Position in 10-20 system (JSON alias: `"name"`)
- `type` (Union[list[str], str]): Electrode shape type(s)
- `current` (float): Current in mA
- `y_direction` (Optional[str]): Reference position for orientation

##### `ElectrodeSettings`

Physical properties of an electrode type.

**Fields:**
- `type` (str): Type identifier (e.g., `"rect_5x7"`)
- `shape` (EnumElectrodeShapes): Geometry (`"ellipse"` or `"rect"`)
- `dimensions` (list[float]): Size in mm
- `thickness` (list[float]): [electrode, gel] thickness in mm

##### `TensorSettings`

Anisotropic conductivity tensor configuration.

**Fields:**
- `tensor_path` (Path): Path to tensor file
- `tensor_type` (TensorType): Tensor type (`"volume_normalized"`, `"mean_conductivity"`, `"direct_mapping"`, `"isotropic"`)

---

### `utility_functions.py`

Helper utilities for the simulation pipeline.

**Location**: `src/2-analysis/3-simulation/utility_functions.py`

#### Functions

##### `parse_settings(path)`

Load JSON configuration file.

**Parameters:**
- `path` (Path): Path to configuration file

**Returns:**
- `dict | None`: Parsed JSON content, or `None` if file not found

##### `set_object_attributes(obj, properties)`

Set attributes on a SimNIBS object from a dictionary.

**Parameters:**
- `obj` (Any): Target object
- `properties` (dict): Key-value pairs to set

**Returns:**
- `Any | None`: The modified object, or `None` if an attribute doesn't exist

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

## See Also

- [Simulation Settings](Simulation-Settings) - Simulation configuration
- [R Functions](R-Functions) - R function reference
