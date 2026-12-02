# FLApy GUI

FLApy GUI is the open-source desktop interface project for [FLApy](https://github.com/niB-gnaW/FLApy2023), a Python package for assessing forest light availability (LAv) and analyzing its three-dimensional heterogeneity (LAH) from airborne laser scanning data.

The GUI is intended to make the FLApy analysis workflow accessible through a desktop application while retaining the scientific methods and data concepts of the FLApy package.

> **Development status:** This repository is being prepared for the GUI project. The application source, supported installation procedure, and release artifacts are not available here yet. This README describes the project and its intended workflow; it is not a claim that those features can currently be run from this repository.

## What FLApy analyzes

- **Light availability (LAv):** light conditions at locations within a forest study area.
- **Light availability heterogeneity (LAH):** spatial variation in LAv, summarized at multiple scales with statistical, spatial, vertical, and three-dimensional indicators.
- **Study-Field Lattice (SFL):** the spatial data structure used by FLApy to organize voxel-based data and analysis results.

## Intended GUI workflow

The planned end-to-end workflow follows the FLApy analysis concepts:

1. Prepare a study area from airborne laser scanning point-cloud data, with optional raster inputs such as a digital elevation model (DEM), digital surface model (DSM), or digital terrain model (DTM).
2. Create or load an SFL for the study area.
3. Calculate LAv using an available analysis method.
4. Interpolate observation-level results to the SFL when needed.
5. Run LAH analysis and inspect or export the resulting indicators.

Specific tools, input formats, calculation options, and output formats will be documented against the implementation when they are available. CPU and any future GPU methods will be identified separately; results from different algorithms should not be assumed equivalent without validation.

## Getting started

Installation and launch instructions will be added when this repository contains a runnable GUI release. For the scientific Python package, see the [FLApy package repository](https://github.com/niB-gnaW/FLApy2023) for its current requirements, installation instructions, examples, and demo data.

## Relationship to the FLApy package

This repository is for the GUI project; it is distinct from the core [FLApy Python package](https://github.com/niB-gnaW/FLApy2023). Refer to the package documentation for its established analysis methods and API. GUI-specific functionality, compatibility, and release requirements will be documented here as the application is developed.

## Citation

If you use the FLApy methods in research, please cite:

> Wang, B., Proctor, C., Yao, Z., Li, N., Chen, Q., Liu, W., Ma, S., Jing, C., Zhou, Z., Liu, W., Ma, Y., Wang, Z., Zhang, Z., & Lin, L. (2024). FLApy: A Python package for evaluating the 3D light availability heterogeneity within forest communities. *Methods in Ecology and Evolution, 15*(9), 1540–1552. https://doi.org/10.1111/2041-210X.14382

## License

The license for this GUI repository will be specified in a repository-level `LICENSE` file before release. See the [FLApy package repository](https://github.com/niB-gnaW/FLApy2023) for the license that applies to the core Python package.
