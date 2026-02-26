# tDCS Anatomy-Montage Optimization

Welcome to the documentation for the tDCS Anatomy-Based Montage Optimization pipeline. This repository supports the publication:

> **Anatomy-informed recommendations for electrode montage and shape in electrical stimulation methods: A tDCS case study**
> Dimitrios Stoupis, Sara Assecondi (2025)

## For Researchers

This documentation is designed for researchers who want to:

- **[Reproduce results](Reproducing-Results)** - Run the complete pipeline to replicate the study findings
- **[Reuse code components](Code-Reuse)** - Adapt specific modules for your own research

> **Not working in brain stimulation?** The statistical modules (GLM, network analysis, PCA) are JSON-configured, domain-agnostic R tools that operate on generic multivariate data. See the [Code Reuse](Code-Reuse) guide for how to adapt them to any workflow involving spatially distributed data.

## Quick Navigation

| I want to... | Go to... |
|--------------|----------|
| Set up the environment | [Getting Started](Getting-Started) |
| Understand the pipeline architecture | [Pipeline Overview](Pipeline-Overview) |
| Reproduce the publication results | [Reproducing Results](Reproducing-Results) |
| Use code components in my own project | [Code Reuse](Code-Reuse) |
| Run GLM analysis | [GLM Analysis](GLM-Analysis) |
| Analyze network-level effects | [Network Analysis](Network-Analysis) |
| Perform PCA on E-field data | [PCA Analysis](PCA-Analysis) |
| Configure simulations | [Simulation Settings](Simulation-Settings) |
| Understand the codebase (maintainers) | [Maintainers Guide](Maintainers-Guide) |

## Scientific Context

### What This Pipeline Does

This computational pipeline investigates how **individual anatomical features** affect **electric field (E-field) distribution** in transcranial direct current stimulation (tDCS). The analysis examines:

```mermaid
graph LR
    A[Anatomical Features] --> B[E-field Distribution]

    subgraph "7 Anatomical Predictors"
        A1[Cortical Thickness]
        A2[Local Gyrification Index]
        A3[Sulcal Depth]
        A4[Cortical Surface Area]
        A5[CSF Thickness]
        A6[Skull Thickness]
        A7[Skin Thickness]
    end

    subgraph "12 Electrode Configurations"
        B1[F3-Fp2 / F3-F4 / P3-Fp2 / P3-P4]
        B2[Rectangular 5x7cm / Circular 1cm / Circular 5cm]
    end
```

### Key Findings

Using data from **N=590 subjects** (HCP-Aging dataset), the analysis reveals:

1. **CSF thickness** is the dominant anatomical predictor of E-field magnitude
2. **Cortical folding** (gyrification, sulcal depth) significantly modulates field distribution
3. **Electrode shape** has minimal impact compared to **electrode placement**
4. Three principal components explain **95.9%** of E-field variability:
   - PC1 (80.1%): Tissue thickness effects (CSF, skull, cortex)
   - PC2 (8.4%): Cortical folding complexity
   - PC3 (7.3%): Montage-specific patterns

### Study Design

```mermaid
flowchart TB
    subgraph Input["Input Data"]
        MRI["T1/T2-weighted MRI<br/>(HCP-Aging, N=590)"]
    end

    subgraph Pipeline["Processing Pipeline"]
        SEG["CHARM Segmentation<br/>Head tissue modeling"]
        FEAT["Feature Extraction<br/>7 anatomical measures"]
        SIM["SimNIBS Simulation<br/>12 electrode configs"]
    end

    subgraph Analysis["Statistical Analysis"]
        GLM["Mixed-Effects GLM<br/>Anatomy → E-field"]
        NET["Network Analysis<br/>Schaefer/Yeo parcellation"]
        PCA["PCA<br/>Dimensionality reduction"]
    end

    MRI --> SEG --> FEAT --> SIM
    SIM --> GLM & NET & PCA
```

## Repository Structure

```
tdcs-anatomy-montage-optimization/
├── config/                    # JSON configuration files
│   ├── 3-simulation/          # Electrode montage definitions
│   └── 3-statistics/          # Analysis parameters
├── data/                      # Supplementary population data
├── src/
│   ├── 0-segmentation/        # CHARM head modeling
│   ├── 2-analysis/            # Feature extraction & simulation
│   │   ├── 0-fitting/         # Atlas registration
│   │   ├── 1-extraction/      # Metric extraction
│   │   ├── 2-conversion/      # Template space projection
│   │   └── 3-simulation/      # tDCS field simulation
│   ├── 3-statistics/          # R statistical analysis
│   │   ├── glm/               # Mixed-effects modeling
│   │   ├── networks/          # Parcellation analysis
│   │   └── pca/               # Principal components
│   └── hpc/                   # SLURM batch scripts
└── docs/                      # This documentation
```

## Provided Data

The repository includes population-level statistics for researchers who want to:
- Validate their own results against our cohort
- Perform exploratory analyses without raw MRI data

| File | Description |
|------|-------------|
| `data/parcel_stats_total.*.csv` | Population means for all anatomical features (N=590) |
| `data/parcel_stats/` | Stratified by age (5-year bins) and sex |
| `data/pca_results_pc1-3.csv` | PCA loadings for new subject projection |
| `data/subject_ids.txt` | HCP-Aging subject identifiers |

## Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| [SimNIBS](https://simnibs.github.io/simnibs/) | 4.0+ | Head modeling, E-field simulation |
| [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/) | 6.0+ | Cortical surface analysis |
| Python | 3.11+ | Simulation pipeline |
| R | 4.0+ | Statistical analysis |

## Citation

If you use this code or data, please cite both the publication and the software:

### Publication
```bibtex
@article{Stoupis2026,
  title = {Anatomy-informed recommendations for electrode montage and shape in electrical stimulation methods: A tDCS case study},
  ISSN = {1741-2552},
  url = {http://dx.doi.org/10.1088/1741-2552/ae4a4e},
  DOI = {10.1088/1741-2552/ae4a4e},
  journal = {Journal of Neural Engineering},
  publisher = {IOP Publishing},
  author = {Stoupis,  Dimitrios and Assecondi,  Sara},
  year = {2026},
  month = feb 
}
```

### Software
```bibtex
@software{dimitrios_stoupis_2026_17701802,
  author       = {Dimitrios Stoupis},
  title        = {{dimst23/tdcs-anatomy-montage-optimization: tDCS
                   Anatomy-Based Montage Analysis Pipeline v1.1.0
                  }},
  month        = jan,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.1.0},
  doi          = {10.5281/zenodo.17701802},
  url          = {https://doi.org/10.5281/zenodo.17701802},
}
```

## Support

- **Issues**: [GitHub Issues](https://github.com/dimst23/tdcs-anatomy-montage-optimization/issues)
- **Documentation**: This wiki
- **Module-specific help**: See README files in each `src/` subdirectory

## License

This project is licensed under the MIT License. See [LICENSE](../LICENSE) for details.
