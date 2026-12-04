# FLApy Desktop

FLApy Desktop is the official desktop application for [FLApy](https://github.com/niB-gnaW/FLApy2023), a Python package for assessing forest light availability (LAv) and analyzing its three-dimensional heterogeneity (LAH) from airborne laser scanning data. It makes the FLApy analysis workflow available through a graphical interface, without requiring a Python environment.

> **Binary-only distribution.** This repository publishes official installers through [Releases](https://github.com/niB-gnaW/FLApy_GUI_official/releases). The desktop application's source code is not included in this repository. The open-source scientific core is available in the [FLApy package repository](https://github.com/niB-gnaW/FLApy2023).

## Download

Get the latest version from the **[latest release](https://github.com/niB-gnaW/FLApy_GUI_official/releases/latest)**.

| Platform | Installer |
| --- | --- |
| Windows x64 | `flapy-setup-<version>-amd64.exe` |
| macOS Apple Silicon (arm64) | `flapy-<version>-arm64.dmg` |

Other release assets (`*.tar.gz`, `*.delta`, `update-*.json`) are used by the in-app updater. Most users do not need to download them.

## Installation

- **Windows:** run `flapy-setup-<version>-amd64.exe`. It installs FLApy Desktop for the current user; Python does not need to be installed separately.
- **macOS:** open `flapy-<version>-arm64.dmg` and drag FLApy into **Applications**. The macOS build is signed with an Apple Developer ID and notarized by Apple.

### Verify your download (optional)

Each installer has a matching `.sha256` file in the release. Place it in the same folder as the installer, then run:

```bash
# macOS
shasum -a 256 -c flapy-<version>-arm64.dmg.sha256
```

```powershell
# Windows (PowerShell): compare the output with the hash in the .sha256 file
(Get-FileHash .\flapy-setup-<version>-amd64.exe -Algorithm SHA256).Hash
```

## Updating

Installed copies can update in place: open **Settings → Software Update** in the app and check for updates. Updates are downloaded from this repository's Releases, verified with an Ed25519 signature before installation, and preserve user settings and project data. Where available, a small incremental patch is downloaded instead of the full package.

## What FLApy analyzes

- **Light availability (LAv):** light conditions at locations within a forest study area.
- **Light availability heterogeneity (LAH):** spatial variation in LAv, summarized at multiple scales with statistical, spatial, vertical, and three-dimensional indicators.
- **Study-Field Lattice (SFL):** the spatial data structure used by FLApy to organize voxel-based data and analysis results.

## Workflow

1. Prepare a study area from airborne laser scanning point-cloud data.
2. Create or load an SFL for the study area.
3. Calculate LAv (the current release provides a CPU implementation validated against the FLApy package).
4. Interpolate observation-level results to the SFL when needed.
5. Run LAH analysis — for a single plot, or in batch over regular blocks or an imported grid (`.shp`, `.geojson`, `.csv`) — then inspect the results in the 3D viewer and charts, and export indicators and figures.

Results from different algorithms should not be assumed equivalent without validation.

## Release notes

Changes for each version are listed on the [Releases](https://github.com/niB-gnaW/FLApy_GUI_official/releases) page.

## Feedback

Please report bugs and feature requests through [Issues](https://github.com/niB-gnaW/FLApy_GUI_official/issues). Include the FLApy Desktop version, your operating system, and the steps needed to reproduce the problem.

For questions about the scientific methods or the Python API, see the [FLApy package repository](https://github.com/niB-gnaW/FLApy2023).

## Citation

If you use FLApy Desktop or the FLApy methods in research, please cite:

> Wang, B., Proctor, C., Yao, Z., Li, N., Chen, Q., Liu, W., Ma, S., Jing, C., Zhou, Z., Liu, W., Ma, Y., Wang, Z., Zhang, Z., & Lin, L. (2024). FLApy: A Python package for evaluating the 3D light availability heterogeneity within forest communities. *Methods in Ecology and Evolution, 15*(9), 1540–1552. https://doi.org/10.1111/2041-210X.14382

## License

FLApy Desktop is distributed as pre-built binaries only; its source code is not published. The core [FLApy package](https://github.com/niB-gnaW/FLApy2023) is open source under the MIT License.
