# Reproducing Results

This guide provides step-by-step instructions for reproducing the results from the publication. The pipeline processes MRI data through segmentation, feature extraction, simulation, and statistical analysis.

## Overview

```mermaid
flowchart LR
    subgraph "Data Acquisition"
        HCP["HCP-Aging Dataset<br/>N=590 subjects"]
    end

    subgraph "Processing"
        SEG["1. Segmentation"]
        FEAT["2. Feature Extraction"]
        SIM["3. Simulation"]
        STAT["4. Statistics"]
    end

    subgraph "Outputs"
        MAPS["Statistical Maps"]
        FIGS["Figures"]
        TAB["Tables"]
    end

    HCP --> SEG --> FEAT --> SIM --> STAT --> MAPS & FIGS & TAB
```

## Prerequisites

Before starting, ensure you have:

1. Completed [Getting Started](Getting-Started.md) setup
2. Access to MRI data (HCP-Aging or your own dataset)
3. Sufficient storage (~50GB per subject for full pipeline)
4. HPC access recommended for large-scale processing

## Step 1: Head Tissue Segmentation

CHARM (Complete Head Anatomy Reconstruction Method) creates subject-specific head models.

### Single Subject

```bash
cd src/0-segmentation

./charm_run.sh \
  --subject HCA6002236 \
  --charm-executable /path/to/charm \
  --charm-settings-path settings/settings_base.ini \
  --fs-subj-dir $SUBJECTS_DIR \
  --run-dir /output/path \
  --t1-path /path/to/T1.nii.gz \
  --t2-path /path/to/T2.nii.gz
```

### Batch Processing (HPC)

```bash
# Edit subject list and paths in the script
vim src/hpc/charm_array.sh

# Submit array job
sbatch --array=1-590%50 src/hpc/charm_array.sh
```

### Outputs

```
m2m_HCA6002236/
├── final_tissues.nii.gz    # Tissue segmentation
├── HCA6002236.msh          # FEM mesh
├── T1fs_nu_conform.nii.gz  # Conformed T1
├── surfaces/               # Cortical surfaces
│   ├── lh.central.gii
│   ├── rh.central.gii
│   └── ...
└── eeg_positions/          # 10-10 electrode positions
    └── EEG10-10_UI_Jurak_2007.csv
```

### Quality Control

```bash
# Check segmentation quality
cd src/2-analysis/1-extraction/utilities/check_subjects
./check_charm.sh $SUBJECT $M2M_DIR

# Visual inspection in Gmsh
gmsh m2m_${SUBJECT}/${SUBJECT}.msh
```

## Step 2: Feature Extraction

### 2.1 Atlas Registration and LGI

```bash
cd src/2-analysis/0-fitting

# Register Schaefer atlas to subject space
./0-0_fit_fs_atlas.sh HCA6002236 $SUBJECTS_DIR

# Compute Local Gyrification Index
./0-1_local_gi_index.sh HCA6002236 $SUBJECTS_DIR
```

### 2.2 Extract Anatomical Features

```bash
cd src/2-analysis/1-extraction

# FreeSurfer cortical metrics
./1-0_fs_stats.sh HCA6002236

# SimNIBS tissue thicknesses
./3-0_simnibs_stats.sh HCA6002236 /path/to/m2m_HCA6002236

# Convert to CSV
./3-1_stats_to_csv.sh HCA6002236
```

### 2.3 Project to Template Space

```bash
cd src/2-analysis/2-conversion

# Project FreeSurfer data to fsaverage with 10mm smoothing
./2-1_fs_to_fsaverage.sh HCA6002236 10

# Project tissue thickness data
./2-2_simnibs_to_fsaverage.sh HCA6002236 10
```

### Batch Processing (HPC)

```bash
# LGI computation (parallel)
sbatch --array=1-590%50 src/hpc/lgi_array.sh
```

## Step 3: Electric Field Simulation

### Configuration

The simulation configuration defines electrode montages:

```json
// config/3-simulation/sim_settings_publication.json
{
  "simulation": {
    "cpus": 5,
    "fields": "eEjJ",           // E-field and current density
    "map_to_surface": true,     // Map to cortical surface
    "electrodes": [
      // F3-Fp2 montage
      [
        {"name": "F3", "type": ["rect_5x7", "circ_1x1", "circ_5x5"], "current": 1},
        {"name": "Fp2", "type": ["rect_5x7", "circ_1x1", "circ_5x5"], "current": -1}
      ],
      // ... additional montages
    ],
    "electrode_settings": [
      {"type": "rect_5x7", "shape": "rect", "dimensions": [50, 70]},
      {"type": "circ_1x1", "shape": "ellipse", "dimensions": [10, 10]},
      {"type": "circ_5x5", "shape": "ellipse", "dimensions": [50, 50]}
    ]
  }
}
```

### Run Simulation

```bash
cd src/2-analysis/3-simulation

# Single subject
python main_sim.py \
  /path/to/m2m_HCA6002236 \
  ../../config/3-simulation/sim_settings_publication.json

# Output structure
# simulations/HCA6002236/
# ├── rect_5x7-F3-Fp2/
# │   ├── HCA6002236_TDCS_1_scalar.msh
# │   └── HCA6002236.E.magn.central.gii
# ├── circ_1x1-F3-Fp2/
# └── ...
```

### Batch Processing (HPC)

```bash
sbatch --array=1-590%50 src/hpc/simulation_array.sh
```

### Map to FSAverage (if needed)

```bash
# Project E-field to fsaverage space
mri_surf2surf --srcsubject HCA6002236 \
  --srcsurfval E.magn.central.mgh \
  --trgsubject fsaverage \
  --trgsurfval E.magn.fsaverage.fwhm10.mgh \
  --hemi lh \
  --fwhm-trg 10
```

## Step 4: Statistical Analysis

### 4.1 GLM Analysis

Mixed-effects regression examining anatomy-field relationships:

```bash
cd src/3-statistics

# Within-montage analysis (each montage separately)
Rscript glm/main.r \
  ../config/3-statistics/data_analysis/glm_within/glm_analysis_within_Emagn.json \
  /path/to/data_analysis \
  lh \
  rect_5x7-F3-Fp2 \
  within

# Repeat for each montage and hemisphere
for montage in rect_5x7-F3-Fp2 circ_1x1-F3-Fp2 rect_5x7-P3-P4; do
  for hemi in lh rh; do
    Rscript glm/main.r config.json /data $hemi $montage within
  done
done
```

**Model specification:**
```
E_field ~ thickness + pial_lgi + sulc + area +
          csf_thickness + skull_thickness + skin_thickness +
          thickness:csf_thickness + thickness:area +
          thickness:sulc:pial_lgi +
          skull_thickness:csf_thickness +
          skin_thickness:skull_thickness +
          (1 | network) + (1 | network:parcel)
```

### 4.2 Network Analysis

Analyze E-field distribution across functional networks:

```bash
# F3-based montages
Rscript networks/main.r \
  ../config/3-statistics/data_analysis/F3_network_analysis_schaefer_7_magnitude.json \
  /path/to/data_analysis \
  ./data/subject_ids.txt \
  network

# P3-based montages
Rscript networks/main.r \
  ../config/3-statistics/data_analysis/P3_network_analysis_schaefer_7_magnitude.json \
  /path/to/data_analysis \
  ./data/subject_ids.txt \
  network
```

### 4.3 PCA Analysis

Principal component analysis of E-field variability:

```bash
Rscript pca/main.r \
  ../config/3-statistics/data_analysis/pca_config.json \
  /path/to/data_analysis
```

**Output:**
- PC1 (80.1%): Tissue thickness effects
- PC2 (8.4%): Cortical folding complexity
- PC3 (7.3%): Montage-specific patterns

### 4.4 PCA-Morphology Correlations

Quantify relationships between PC scores and anatomical features:

```bash
# Using provided population data
Rscript subject_correlations.r \
  --pca data/pca_results_pc1-3.csv \
  --input data/parcel_stats_total.fsaverage.fwhm10.Schaefer2018_500Parcels_17Networks_order.n_590.csv \
  --type 1 \
  --output results/pca_morphology_correlations.csv
```

## Reproducing Specific Figures

### Figure: Network Box Plots

```bash
Rscript networks/main.r \
  config/3-statistics/data_analysis/F3_network_analysis_schaefer_7_magnitude.json \
  /data network

# Output: publication/figures/network_boxplots.pdf
```

### Figure: GLM Brain Maps

```bash
Rscript glm/main.r config.json /data lh rect_5x7-F3-Fp2 within

# Output: publication/figures/z_fdr_thickness_lh.png
```

### Figure: PCA Loadings

```bash
Rscript pca/main.r config.json /data

# Output: publication/figures/pca_loadings_pc1_pc2.pdf
```

## Using Provided Population Data

If you don't have access to raw MRI data, you can still reproduce statistical analyses using the provided population statistics:

### Available Data

| File | Description |
|------|-------------|
| `data/parcel_stats_total.*.csv` | N=590 population means |
| `data/parcel_stats/age_*_gender_*.csv` | Stratified subgroups |
| `data/pca_results_pc1-3.csv` | PCA loadings |

### File Format

```csv
"parcel","variable","mean","std","median","iqr","n_subjects"
"LH_ContA_Cingm_1","cortical_thickness",2.45,0.23,2.47,0.31,590
"LH_ContA_Cingm_1","csf_thickness",12.34,2.11,12.01,2.89,590
...
```

### Example: Stratified Analysis

```bash
# Correlations for females aged 55-60
Rscript subject_correlations.r \
  --pca data/pca_results_pc1-3.csv \
  --input data/parcel_stats/parcel_stats.fsaverage.fwhm10.Schaefer2018_500Parcels_17Networks_order.age_55-60.gender_F.n_46.csv \
  --type 1 \
  --output results/females_55-60_correlations.csv
```

## Expected Results

### Key Statistical Findings

| Analysis | Key Finding |
|----------|-------------|
| GLM | CSF thickness strongest predictor (largest |z|) |
| Network | Frontal montages: higher E-field in somatomotor |
| Network | Parietal montages: higher E-field in visual |
| PCA | 3 PCs explain 95.9% variance |

### Threshold for Significance

- E-field efficacy threshold: 0.15 V/m
- Statistical significance: |z| > 1.96 (FDR-corrected)

## Troubleshooting

### Simulation Fails

```bash
# Check mesh quality
meshio-info m2m_${SUBJECT}/${SUBJECT}.msh

# Verify electrode positions exist
ls m2m_${SUBJECT}/eeg_positions/
```

### Statistics Memory Issues

```r
# For large datasets, increase R memory limit
options(java.parameters = "-Xmx8g")

# Or process in chunks
subjects_chunk <- subjects[1:100]
```

### Missing Dependencies

```bash
# Python
poetry install --no-interaction

# R
renv::restore()
```

## Next Steps

- [Code Reuse](Code-Reuse.md) - Adapt components for your own research
- [GLM Analysis](Statistics/GLM-Analysis.md) - Detailed GLM documentation
- [PCA Analysis](Statistics/PCA-Analysis.md) - PCA methodology details
