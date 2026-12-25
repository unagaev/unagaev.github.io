---
layout: page
title: LAVEO
description: Lavender field mapping from Sentinel-2 imagery with deep learning
img: assets/img/projects/laveo.png
importance: 1
category: personal
github: https://github.com/unagaev/laveo
related_publications: false
---

**LAVEO (Lavender Area Vectorisation with Earth Observation)** maps lavender fields from Sentinel-2 satellite imagery using
deep learning and geospatial post-processing. The study area is Dobrich Province, Bulgaria, one of Europe's main lavender
growing regions.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/laveo.png" title="LAVEO predictions" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Lavender field predictions over Sentinel-2 imagery, Dobrich Province, Bulgaria.
</div>

### Workflow

1. **Satellite imagery:** Sentinel-2 scenes acquired during the lavender flowering period, when fields are most distinct.
2. **Segmentation:** a ResUNet model predicts lavender areas from image patches.
3. **Raster to vector:** binary prediction rasters are converted into polygons.
4. **Area filtering:** polygons smaller than 0.5 ha (5,000 m²) are removed.
5. **Simplification:** polygon boundaries are simplified while topology is preserved.

**Stack:** Python, PyTorch, Rasterio, GeoPandas, Shapely, Sentinel-2.

**Status:** research and development, currently evaluated for cross-region transferability (Bulgaria and France) and
boundary quality. Presented at UKEO 2026, University of Warwick.

[View the code on GitHub](https://github.com/unagaev/laveo)
