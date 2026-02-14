# Simulation Settings

This document describes the JSON configuration format for tDCS electric field simulations.

## Overview

Simulation settings control the SimNIBS-based electric field computations. Configuration files are located in `config/3-simulation/`.

## Configuration Format

### Example Configuration

```json
{
  "simulation": {
    "sim_type": "single",
    "cpus": 5,
    "fields": "eEjJ",
    "output_path": "simulations/",
    "map_to_surface": true,
    "map_to_fsaverage": false,
    "electrodes": [
      [
        {
          "name": "F3",
          "type": ["rect_5x7", "circ_1x1", "circ_5x5"],
          "current": 1,
          "y_direction": "CPz"
        },
        {
          "name": "Fp2",
          "type": ["rect_5x7", "circ_1x1", "circ_5x5"],
          "current": -1,
          "y_direction": "Fp1"
        }
      ]
    ],
    "electrode_settings": [
      {
        "type": "circ_1x1",
        "shape": "ellipse",
        "dimensions": [10, 10],
        "thickness": [1, 1]
      },
      {
        "type": "circ_5x5",
        "shape": "ellipse",
        "dimensions": [50, 50],
        "thickness": [1, 1]
      },
      {
        "type": "rect_5x7",
        "shape": "rect",
        "dimensions": [50, 70],
        "thickness": [1, 1]
      }
    ]
  }
}
```

## Configuration Options

### Top-Level Settings

| Field | Description | Type | Example |
|-------|-------------|------|---------|
| `sim_type` | Simulation type | string | `"single"` |
| `cpus` | Number of CPUs for parallel processing | integer | `5` |
| `fields` | Field components to compute | string | `"eEjJ"` (E-field and current density) |
| `output_path` | Output directory for simulation results | string | `"simulations/"` |
| `map_to_surface` | Map fields to cortical surface | boolean | `true` |
| `map_to_fsaverage` | Project fields to fsaverage template | boolean | `false` |

### Electrode Definitions

Each montage is an array of electrode definitions (anode + cathode pairs):

| Field | Description | Type | Example |
|-------|-------------|------|---------|
| `name` | Electrode position (10-20 system) | string | `"F3"` |
| `type` | Electrode shape type(s) | string or array | `["rect_5x7", "circ_1x1"]` |
| `current` | Current intensity in mA (positive = anode) | number | `1` |
| `y_direction` | Reference position for electrode orientation | string | `"CPz"` |

**Notes:**
- `type` can be a single string or an array to run multiple electrode shapes per montage
- Sum of currents across electrodes in a montage must equal 0
- `y_direction` defines the orientation of the electrode using another EEG position

### Electrode Settings

Each entry in `electrode_settings` defines the physical properties of an electrode type:

| Field | Description | Type | Example |
|-------|-------------|------|---------|
| `type` | Electrode type identifier | string | `"rect_5x7"` |
| `shape` | Electrode geometry | string | `"rect"` or `"ellipse"` |
| `dimensions` | Size in mm [width, height] or [d1, d2] | array | `[50, 70]` |
| `thickness` | [electrode, gel] thickness in mm | array | `[1, 1]` |

## Electrode Positions

Electrodes are positioned using the 10-20 EEG system:

```
        Nz
         |
    Fp1--Fpz--Fp2
   /  \   |   /  \
  F7--F3--Fz--F4--F8
  |    \  |  /    |
  T3--C3--Cz--C4--T4
  |    /  |  \    |
  T5--P3--Pz--P4--T6
   \  /   |   \  /
    O1---Oz---O2
         |
        Iz
```

## Running Simulations

```bash
python src/2-analysis/3-simulation/main_sim.py \
  /path/to/m2m_subject \
  config/3-simulation/sim_settings_publication.json
```

### HPC Batch Processing

```bash
sbatch --array=1-100%10 src/hpc/simulation_array.sh
```

## See Also

- [Pipeline Overview](Pipeline-Overview) - Overall workflow
- [Analysis Configs](Analysis-Configs) - Statistical analysis configuration
- [Python Modules](Python-Modules) - Simulation code reference
