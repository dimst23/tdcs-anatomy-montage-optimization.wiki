# Pipeline Overview

This document provides a comprehensive overview of the tDCS anatomy-montage optimization pipeline architecture, data flow, and processing stages.

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Input["Input Data"]
        T1["T1-weighted MRI"]
        T2["T2-weighted MRI<br/>(optional)"]
        FS["FreeSurfer<br/>recon-all output"]
    end

    subgraph Stage0["Stage 0: Segmentation"]
        CHARM["CHARM<br/>Head tissue segmentation"]
        M2M["m2m_subject/<br/>Head model output"]
    end

    subgraph Stage2["Stage 2: Analysis"]
        direction TB
        FIT["0-fitting/<br/>Atlas registration, LGI"]
        EXT["1-extraction/<br/>Feature extraction"]
        CONV["2-conversion/<br/>fsaverage projection"]
        SIM["3-simulation/<br/>SimNIBS E-field"]
    end

    subgraph Stage3["Stage 3: Statistics"]
        GLM["glm/<br/>Mixed-effects models"]
        NET["networks/<br/>Parcellation analysis"]
        PCA["pca/<br/>Principal components"]
    end

    subgraph Output["Outputs"]
        MAPS["Statistical maps"]
        FIGS["Publication figures"]
        CSV["Result tables"]
    end

    T1 & T2 --> CHARM --> M2M
    FS --> FIT
    M2M --> FIT --> EXT --> CONV --> SIM
    SIM --> GLM & NET & PCA
    GLM & NET & PCA --> MAPS & FIGS & CSV

    style Stage0 fill:#e1f5fe
    style Stage2 fill:#fff3e0
    style Stage3 fill:#e8f5e9
```

## Detailed Data Flow

### Stage 0: Head Tissue Segmentation

```mermaid
flowchart LR
    subgraph Input
        MRI["MRI Images<br/>T1 + T2"]
        INI["settings.ini<br/>CHARM config"]
    end

    subgraph CHARM["CHARM Processing"]
        SEG["Tissue<br/>Segmentation"]
        MESH["Mesh<br/>Generation"]
        EEG["EEG Position<br/>Mapping"]
    end

    subgraph Output["m2m_subject/"]
        TISSUES["final_tissues.nii.gz"]
        FEM["subject.msh<br/>FEM mesh"]
        SURF["Surfaces/<br/>pial, white, etc."]
        ELEC["eeg_positions/"]
    end

    MRI --> SEG
    INI --> SEG
    SEG --> MESH --> FEM
    SEG --> TISSUES
    SEG --> SURF
    MESH --> EEG --> ELEC
```

**Key outputs:**
- `final_tissues.nii.gz` - Tissue segmentation volume (skin, skull, CSF, GM, WM, etc.)
- `subject.msh` - Tetrahedral finite element mesh
- Cortical surfaces in multiple formats (FreeSurfer, GIFTI)

### Stage 2: Feature Extraction and Simulation

```mermaid
flowchart TB
    subgraph Fitting["0-fitting: Atlas Registration"]
        FS_ATLAS["FreeSurfer Atlas<br/>Schaefer parcellation"]
        LGI["Local Gyrification<br/>Index (LGI)"]
    end

    subgraph Extraction["1-extraction: Metrics"]
        CORT["Cortical Metrics<br/>thickness, area, sulc"]
        TISSUE["Tissue Thickness<br/>CSF, skull, skin"]
    end

    subgraph Conversion["2-conversion: Template Space"]
        PROJ["Project to<br/>fsaverage"]
        SMOOTH["Spatial Smoothing<br/>10mm FWHM"]
    end

    subgraph Simulation["3-simulation: E-field"]
        CONFIG["JSON Config<br/>Montages"]
        SIMNIBS["SimNIBS<br/>FEM solver"]
        EFIELD["E-field Maps<br/>magnitude, normal"]
    end

    Fitting --> Extraction --> Conversion
    CONFIG --> SIMNIBS
    Conversion --> SIMNIBS --> EFIELD
```

#### Anatomical Features Extracted

| Feature | Source | Script |
|---------|--------|--------|
| Cortical thickness | FreeSurfer | `1-0_fs_stats.sh` |
| Surface area | FreeSurfer | `1-0_fs_stats.sh` |
| Sulcal depth | FreeSurfer | `1-0_fs_stats.sh` |
| Local gyrification index | FreeSurfer LGI | `0-1_local_gi_index.sh` |
| CSF thickness | SimNIBS | `3-0_simnibs_stats.sh` |
| Skull thickness | SimNIBS | `3-0_simnibs_stats.sh` |
| Skin thickness | SimNIBS | `3-0_simnibs_stats.sh` |

### Stage 3: Statistical Analysis

```mermaid
flowchart LR
    subgraph Input
        ANAT["Anatomical<br/>Features"]
        EFIELD["E-field<br/>Data"]
        CONFIG["JSON<br/>Config"]
    end

    subgraph GLM["GLM Analysis"]
        FORMULA["Model Formula<br/>E ~ anatomy + (1|network)"]
        LMER["lme4::lmer()<br/>Mixed effects"]
        ZMAP["Z-statistic<br/>Brain maps"]
    end

    subgraph Network["Network Analysis"]
        PARCEL["Parcellation<br/>Schaefer 500"]
        NETSTAT["Per-network<br/>Statistics"]
        BOXPLOT["Distribution<br/>Plots"]
    end

    subgraph PCA["PCA Analysis"]
        DEMOG["Demographic<br/>Regression"]
        PRCOMP["prcomp()<br/>Decomposition"]
        LOAD["PC Loadings<br/>& Scores"]
    end

    Input --> GLM & Network & PCA
    GLM --> ZMAP
    Network --> BOXPLOT
    PCA --> LOAD
```

## Electrode Montages

The pipeline simulates 12 electrode configurations (4 montages x 3 shapes):

```mermaid
graph TB
    subgraph Montages["Electrode Montages"]
        M1["F3-Fp2<br/>Frontal asymmetric"]
        M2["F3-F4<br/>Frontal symmetric"]
        M3["P3-Fp2<br/>Parietal asymmetric"]
        M4["P3-P4<br/>Parietal symmetric"]
    end

    subgraph Shapes["Electrode Shapes"]
        S1["Rectangular<br/>5 x 7 cm"]
        S2["Circular<br/>1 cm diameter"]
        S3["Circular<br/>5 cm diameter"]
    end

    Montages --> |"x"| Shapes --> |"="| C["12 Configurations"]
```

### Montage Naming Convention

| Config ID | Montage | Shape | Full Name |
|-----------|---------|-------|-----------|
| `rect_5x7-F3-Fp2` | F3-Fp2 | Rectangular | F3-Fp2 (R5x7) |
| `circ_1x1-F3-Fp2` | F3-Fp2 | Circular 1cm | F3-Fp2 (C1) |
| `circ_5x5-F3-Fp2` | F3-Fp2 | Circular 5cm | F3-Fp2 (C5) |
| ... | ... | ... | ... |

## Processing Modes

### Single Subject Processing

```bash
# Sequential execution for one subject
./src/0-segmentation/charm_run.sh --subject SUB001 ...
./src/2-analysis/0-fitting/0-0_fit_fs_atlas.sh SUB001 $SUBJECTS_DIR
./src/2-analysis/1-extraction/1-0_fs_stats.sh SUB001
# ... continue through pipeline
```

### HPC Batch Processing

```mermaid
flowchart LR
    subgraph SLURM["SLURM Array Jobs"]
        ARR["--array=1-590%50"]
        PAR["50 concurrent<br/>jobs"]
    end

    subgraph Scripts
        CHARM_ARR["charm_array.sh"]
        LGI_ARR["lgi_array.sh"]
        SIM_ARR["simulation_array.sh"]
    end

    ARR --> PAR --> Scripts
```

```bash
# Submit array job for 590 subjects, 50 concurrent
sbatch --array=1-590%50 src/hpc/charm_array.sh
sbatch --array=1-590%50 src/hpc/simulation_array.sh
```

## Configuration System

All analyses are controlled via JSON configuration files:

```mermaid
graph TB
    subgraph Config["config/"]
        SIM_CFG["3-simulation/<br/>sim_settings_publication.json"]
        STAT_CFG["3-statistics/data_analysis/<br/>glm_analysis_within_Emagn.json"]
        NET_MAP["3-statistics/network_mappings/<br/>Schaefer parcellation JSONs"]
    end

    subgraph Simulation
        ELECTRODES["Electrode definitions"]
        FIELDS["Field outputs (E, J)"]
    end

    subgraph Statistics
        REGRESSORS["GLM regressors"]
        INTERACTIONS["Interaction terms"]
        ATLAS["Parcellation atlas"]
    end

    SIM_CFG --> ELECTRODES & FIELDS
    STAT_CFG --> REGRESSORS & INTERACTIONS & ATLAS
    NET_MAP --> ATLAS
```

### Path Resolution

Configuration files support two path types:

| Prefix | Resolution |
|--------|------------|
| (none) | Relative to `BASE_DATA_DIR` argument |
| `./` | Relative to current working directory |

Example:
```json
{
  "paths": {
    "data": "data_analysis/fsaverage",          // BASE_DATA_DIR/data_analysis/fsaverage
    "subjects": "./data/subject_ids.txt"         // ./data/subject_ids.txt (cwd)
  }
}
```

## Output Structure

```
<output_directory>/
├── simulations/
│   └── <subject>/
│       ├── <montage>/
│       │   ├── subject_TDCS_1_scalar.msh      # Full head E-field
│       │   ├── subject_TDCS_1_scalar_central.stl
│       │   └── subject.E.magn.*.gii           # Surface-mapped fields
│       └── ...
├── data_analysis/
│   ├── fsaverage/
│   │   └── <subject>/
│   │       ├── lh.thickness.fsaverage.fwhm10.mgh
│   │       ├── rh.pial_lgi.fsaverage.fwhm10.mgh
│   │       └── ...
│   └── pub_subj_map/
│       └── statistical_maps/
│           ├── within/
│           │   ├── z_fdr_thickness_lh.mgh
│           │   └── ...
│           └── across/
└── publication/
    └── figures/
        ├── network_boxplots.pdf
        ├── pca_loadings.pdf
        └── ...
```

## Dependencies Between Stages

```mermaid
graph TD
    S0["Stage 0<br/>Segmentation"] --> S2_0["Stage 2.0<br/>Fitting"]
    S2_0 --> S2_1["Stage 2.1<br/>Extraction"]
    S2_1 --> S2_2["Stage 2.2<br/>Conversion"]
    S2_2 --> S2_3["Stage 2.3<br/>Simulation"]
    S2_3 --> S3["Stage 3<br/>Statistics"]

    FS["FreeSurfer<br/>recon-all"] --> S2_0
    FS --> S2_1

    style S0 fill:#e1f5fe
    style S2_0 fill:#fff3e0
    style S2_1 fill:#fff3e0
    style S2_2 fill:#fff3e0
    style S2_3 fill:#fff3e0
    style S3 fill:#e8f5e9
```

**Note:** FreeSurfer `recon-all` must be completed before starting Stage 2. Stage 0 (CHARM) and FreeSurfer can run in parallel.

## Next Steps

- [Getting Started](Getting-Started.md) - Set up your environment
- [Reproducing Results](Reproducing-Results.md) - Run the complete pipeline
- [Code Reuse](Code-Reuse.md) - Adapt components for your research
