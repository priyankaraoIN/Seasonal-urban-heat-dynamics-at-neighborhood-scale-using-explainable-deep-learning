# Seasonal-urban-heat-dynamics-at-neighborhood-scale-using-explainable-deep-learning
climate-resilient, digital twin-ready green planning

# Decoding Seasonal Urban Heat Dynamics at Neighborhood-Scale Using Explainable Deep Learning

[![Journal](https://img.shields.io/badge/Science%20of%20The%20Total%20Environment-Vol.%201047%20(2026)-blue)](https://doi.org/10.1016/j.scitotenv.2026.181973)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.scitotenv.2026.181973-informational)](https://doi.org/10.1016/j.scitotenv.2026.181973)
[![License](https://img.shields.io/badge/License-Apache--2.0-green.svg)](LICENSE)

Code and geospatial workflows supporting microscale (**200 × 200 m**) seasonal Land Surface Temperature (LST) clustering and **explainable Convolutional Neural Network (CNN)** modeling for climate-resilient, digital twin-ready urban green planning in Bologna, Italy.

---

## Paper Citation

If you use this repository or methodology in your research, please cite:

> Rao, P., Tassinari, P., & Torreggiani, D. (2026). Decoding seasonal urban heat dynamics at neighborhood-scale using explainable deep learning for climate-resilient, digital twin-ready green planning. *Science of The Total Environment*, 1047, 181973. https://doi.org/10.1016/j.scitotenv.2026.181973

---

## Overview

Understanding intra-annual urban thermal dynamics at neighborhood resolution is essential for targeted green infrastructure planning under intensifying heat stress. This repository implements a twofold, interpretable GeoAI workflow:

1. **Unsupervised Seasonal Thermal Clustering:** Applies **k-means clustering** on downscaled, grid-aggregated seasonal LST to delineate thermally distinct neighborhood regimes across seasons.
2. **Explainable Deep Learning & Benchmarking:** Trains a **Convolutional Neural Network (CNN)**—benchmarked against **Support Vector Machine (SVM)**, **Random Forest (RF)**, and **XGBoost** using paired statistical significance tests—and applies **permutation-based feature importance** to quantify how morphological and socioeconomic factors drive seasonal LST.

---

## Data Sources & Study Area

- **Study Area:** Municipality of **Bologna**, Emilia-Romagna region, northern Italy (a densely urbanized city with diverse urban morphology across six administrative districts); analyzed across seasons at a microscale **200 × 200 m** analytical grid.
- **Remote Sensing & Spatial Data:**
  - **Satellite-Derived Land Surface Temperature (LST):** Statistically downscaled to **10 m** spatial resolution and aggregated to the **200 × 200 m** neighborhood grid across seasons.
  - **Urban Morphological & Socioeconomic Layers:** High-resolution built surface, tree cover, population density, land-use classes, and settlement zone datasets.
- **Target Variable:** Seasonal Land Surface Temperature (**LST**) at **200 × 200 m** grid resolution.
- **Predictor Variables:**
  - **Urban Morphology & Land Cover:** Built surface proportion, tree cover, land-use classes, and settlement zones.
  - **Socioeconomic Context:** Population density.

---

<!--
## Repository Structure

Update the directory tree below to match the exact scripts and files in this repository:

```text
Seasonal-urban-heat-dynamics-at-neighborhood-scale-using-explainable-deep-learning/
├── data/                  # 200 × 200 m grid features, boundaries, or data preparation notes
├── notebooks/             # Clustering, model benchmarking, and XAI notebooks
├── scripts/               # LST downscaling/aggregation, k-means, CNN/ML training, and permutation importance
├── outputs/               # Seasonal cluster maps, model comparison metrics, and feature importance plots
├── requirements.txt       # Python dependencies
├── LICENSE                # Apache License 2.0
└── README.md
-->
