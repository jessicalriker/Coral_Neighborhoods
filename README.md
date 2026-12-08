# Coral Neighborhoods: Spatial Clustering & Colony Spacing on Moore Reef

Reproducible Quarto analysis and spatial data workflow for **EV5502**, examining how coral colony footprint size and morphotaxon identity relate to nearest-neighbor spacing, boundary contact, and multi-scale clustering across three benthic reef plots on Moore Reef, Great Barrier Reef (Reef Back `BA`, Reef Front `FR4`, and Reef Lagoon `LA`).

## Overview

This repository houses the R/Quarto analytical pipeline and rendered outputs supporting the accompanying ArcGIS Pro and ArcGIS StoryMaps project. Spatial geoprocessing (planar colony footprint areas, edge-to-edge nearest-neighbor tables, and 10-step Ripley's K clustering analyses with simulation confidence envelopes) was conducted in ArcGIS Pro using **GDA2020 / MGA Zone 55 (EPSG: 7855)** for metric area and distance calculations (with **WGS 1984 Web Mercator** used for ArcGIS Online web maps), paired with statistical modeling in R.

## Repository Structure

* `Coral_Neighborhoods.Rproj` — RStudio project file.
* `Coral_arcGIS_analysis.qmd` — Main Quarto source document containing data cleaning, proximity and boundary-contact summaries, Wilcoxon rank-sum tests, Spearman rank correlations, and figure/table generation.
* `Coral_arcGIS_analysis.html` — Rendered HTML report of the analysis.
* `Coral_arcGIS_analysis.tex` & `Coral_arcGIS_analysis.log` — LaTeX intermediate and compilation log files generated during rendering.
* `Coral_arcGIS_analysis_files/` — Supporting rendered assets for the Quarto HTML document.
* `data/` — Input attribute and proximity exports from ArcGIS Pro.
* `outputs/` — Exported figures and summary tables (such as `fig_same_vs_diff_taxa.png`, `fig_ripleys_k.png`, and `tbl_proximity_summary.png`).

## Key Analytical Steps (`Coral_arcGIS_analysis.qmd`)

* **Data Standardization & Filtering:** Standardizes site codes (`FR4`) and morphotaxon fields (`CLEANEDPRE` / `CLEANEDPRE_1` for `BA` and `LA`; `PRED_DESC_` / `PRED_DESC1` for `FR4`), removes self-matches (`IN_FID != NEAR_FID`), and retains `NEAR_DIST == 0` records representing touching or overlapping colony boundaries.
* **Boundary Contact & Proximity Summaries:** Quantifies zero-distance boundary contact rates across same- and different-morphotaxon neighbor pairs and summarizes closest nearest-neighbor distances by site and neighbor type.
* **Hypothesis Testing & Correlations:** Uses Wilcoxon rank-sum tests (`wilcox.test`) to compare closest same- vs. different-morphotaxon distances and Spearman rank correlations (`cor.test(..., method = "spearman")`) to test relationships between colony area and nearest-neighbor distance.
* **Visualization:** Exports publication-ready figures and summary tables into `outputs/` using `ggplot2` and `gridExtra`.

## Requirements & How to Run

1. Open `Coral_Neighborhoods.Rproj` in RStudio.
2. Ensure required R packages are installed (`tidyverse`, `readxl`, `scales`, `gridExtra`, `grid`).
3. Render `Coral_arcGIS_analysis.qmd` to regenerate the HTML report and updated files in `outputs/`.

## Data & Attribution

* **Benthic Orthomosaics & Polygons:** Mapped from Australian Institute of Marine Science (AIMS) EcoRRAP orthomosaics (`ONMO_BA1S_P1_202110_refGR.tif`, `ONMO_LA1S_P1_202110_refGR.tif`, `ONMO_FR1S_P2_202110_refGR.tif`) and digitized coral colony polygons (`BA`, `FR4`, `LA`) shared via the JCU ArcGIS Online organization.
* **Author:** Jessica Riker (`jessicalriker`)
