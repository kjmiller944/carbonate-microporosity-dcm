# Carbonate Microporosity Dataset

A high-resolution, 3D imaging dataset of carbonate rock samples with segmented microporous features. This dataset contains X-ray microtomography (µCT) data processed to identify and quantify microporosity in carbonate rock samples using data-constrained modeling. This is the companion dataset to work published in [[1](#references)].

## Dataset Overview

This repository contains processed µCT scan data for three types of carbonate rock samples: grain-supported, intermediate, and micrite-supported.

<p align="center">
  <img src="docs/proportions.jpg" alt="Sample grain vs micrite proportion illustration" style="max-width: 500px; margin: 24px 0;">
</p>

Each sample includes three types of image data:
1. **Porosity maps** - Grayscale images showing pore space distribution
2. **Segmented labels** - Classification masks identifying different pore types/features
3. **Boundary masks** - Region of interest masks defining valid analysis areas

<p align="center">
  <img src="docs/panels.jpg" alt="Sample grain vs micrite proportion illustration" style="max-width: 1000px; margin: 24px 0;">
</p>

```
data/
├── MA3b-1/                    # Sample 1 (3,281 slices)
│   ├── labels/                # Segmented label maps
│   ├── mask/                  # Sample boundary mask
│   └── porosity/              # Porosity intensity maps
└── MA3b-3/                    # Sample 2 (2,730 slices)
    ├── labels/                # Segmented label maps
│   ├── mask/                  # Sample boundary mask
    └── porosity/              # Porosity intensity maps
```

### Data Specifications

**Label Values:**
- `1` = Grain (calcite crystals and skeletal fragments)
- `2` = Micrite (fine-grained carbonate matrix)
- `3` = Pore (void space)

**Porosity Maps:**
- Values range from 0.0 to 1.0 representing the local void fraction

**Boundary Masks:**
- `0` = Outside sample region
- `1` = Inside sample region (valid analysis area)

### File Format

- **Format**: TIFF (Tag Image File Format)
- **Naming convention**: `{sample}_{type}_{slice:04d}.tif`
  - Example: `MA3b-1_porosity_0001.tif`
- **Bit depth**: Preserved 16-bit dynamic range

## How to Download

## License

This dataset is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

When using this dataset, you must cite the original publication [[1](#references)]. See the [LICENSE](LICENSE) file for full details.

## References

[1] Miller, K., Vanorio, T., Yang, S., & Xiao, X. (2019). A scale-consistent method for imaging porosity and micrite in dual-porosity carbonate rocks. *Geophysics*, 84(3), MR115-MR127. doi: [10.1190/geo2018-0365.1](https://doi.org/10.1190/geo2018-0365.1)

---

**Dataset Version**: 1.0  
**Last Updated**: October 2025

