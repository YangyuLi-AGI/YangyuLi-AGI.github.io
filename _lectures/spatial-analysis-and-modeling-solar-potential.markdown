---
layout: page
title: Solar Suitability Map in Salzburg City
image: /assets/images/lectures/spatial-analysis-and-modeling/solar_irradiance.png
excerpt: Solar Potential, Solar Irradiance, Hard Exclusion, Soft Exclusion, Multi Criteria Evaluation
permalink: /lectures/solar-suitability-map-salzburg/
custom_class: lecture-detail
semester: 2026SS
semester_order: 2
course: Spatial Analysis and Modeling course
---
## Project Overview

This project investigates the suitability of ground-mounted photovoltaic (PV) development in the City of Salzburg using raster-based spatial analysis and map algebra. The objective was to identify suitable locations by integrating terrain characteristics, solar radiation, land-use constraints, accessibility, and electrical grid infrastructure into a single suitability model.

The entire workflow was implemented in ArcGIS Pro and demonstrates how multiple geospatial datasets can be transformed into decision-support information through raster processing and Multi-Criteria Evaluation (MCE).  

---

## Workflow

The project followed a complete GIS analysis workflow:

- Data preparation using open datasets from Land Salzburg, OpenStreetMap, OpenInfraMap and Copernicus.

- Terrain analysis including hillshade, slope, aspect and terrain-corrected solar radiation modelling.

- Hard and soft exclusion analysis to remove environmentally or technically unsuitable areas.

- Standardization of multiple suitability criteria into a common 0–1 scale.

- Multi-Criteria Evaluation using weighted map algebra.

- Generation of the final solar suitability map for Salzburg.  

---

## Spatial Criteria

Five major criteria were incorporated into the suitability model:

| Criterion | Purpose |
| :--- | :--- |
| Annual Solar Irradiance | Maximize energy production |
| Slope | Prefer gentle terrain suitable for construction |
| Agricultural Land Value | Reduce conflicts with productive farmland |
| Distance to Roads | Improve accessibility during construction and maintenance |
| Distance to Electrical Grid | Reduce grid connection cost |

These criteria were combined using weighted raster overlay after applying hard and soft exclusion masks. Different weighting scenarios were also evaluated to investigate how planning priorities influence the spatial distribution of suitable areas.  

---

## Key Results

The final suitability map highlights the most promising locations for future ground-mounted PV development within Salzburg.

The analysis shows that although large portions of the municipality are excluded because of forests, protected areas, water bodies, transport infrastructure and urban development, several highly suitable candidate areas remain. By integrating environmental constraints with infrastructure accessibility, the workflow provides a transparent and reproducible framework for supporting renewable energy planning.  

---

## Final Solar Suitability Map

![Final Solar Suitability Map](/assets/images/lectures/spatial-analysis-and-modeling/final_suitability_map.png)

---

## Project Report
<iframe 

src="/assets/images/lectures/spatial-analysis-and-modeling/Solar_potential_report.pdf"

width="100%"

height="700px"

style="border:none; border-radius:12px;">

</iframe>

<p style="margin-top:12px; font-size:0.95rem; color:#666; font-style:italic;">

Presentation slides discussing practical implementation strategies of Map Algebra in different GIS environments.

</p>

