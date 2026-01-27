# Simulation Settings

This document describes the JSON configuration format for tDCS electric field simulations.

## Overview

Simulation settings control the SimNIBS-based electric field computations. Configuration files are located in `config/3-simulation/`.

## Configuration Format

### Example Configuration

```json
{
  "montages": [
    {
      "name": "F3-Fp2",
      "anode": {
        "center": "F3",
        "size": [50, 50],
        "current": 2.0
      },
      "cathode": {
        "center": "Fp2",
        "size": [50, 50],
        "current": -2.0
      }
    }
  ],
  "outputs": {
    "field_components": ["Emagn", "Enorm"],
    "surfaces": ["central", "pial"],
    "format": "mgz"
  },
  "processing": {
    "smooth_fwhm": 10,
    "template": "fsaverage"
  }
}
```

## Configuration Options

### Montages

| Field | Description | Type | Example |
|-------|-------------|------|---------|
| `name` | Montage identifier | string | `"F3-Fp2"` |
| `anode.center` | Anode position (10-20 system) | string | `"F3"` |
| `anode.size` | Electrode dimensions [mm] | array | `[50, 50]` |
| `anode.current` | Current intensity [mA] | number | `2.0` |
| `cathode.center` | Cathode position | string | `"Fp2"` |
| `cathode.size` | Electrode dimensions [mm] | array | `[50, 50]` |
| `cathode.current` | Current intensity [mA] | number | `-2.0` |

### Outputs

| Field | Description | Values |
|-------|-------------|--------|
| `field_components` | Electric field outputs | `"Emagn"` (magnitude), `"Enorm"` (normal), `"Etang"` (tangential) |
| `surfaces` | Surfaces to extract | `"central"`, `"pial"`, `"white"` |
| `format` | Output file format | `"mgz"`, `"gii"`, `"nii"` |

### Processing

| Field | Description | Default |
|-------|-------------|---------|
| `smooth_fwhm` | Smoothing kernel FWHM [mm] | `10` |
| `template` | Template space | `"fsaverage"` |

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

- [Pipeline Overview](../Pipeline-Overview.md) - Overall workflow
- [Analysis Configs](Analysis-Configs.md) - Statistical analysis configuration
