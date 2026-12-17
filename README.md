🌊 Hydrological Modeling & Watershed Analysis | Dahab, South Sinai, Egypt
📌 Project Overview
This project presents a comprehensive DEM-based hydrological modeling and watershed delineation workflow for the Dahab Region in South Sinai, Egypt, executed entirely in QGIS. By leveraging 30m digital elevation data, the study extracts natural drainage networks, classifies stream orders, and delineates primary hydrological basins to support flood risk assessment and water resource management in arid mountainous environments.
Dahab Hydrological Map
🛠️ Methodology & GIS Workflow
Data Acquisition & Preprocessing:
Acquired USGS SRTM 1 Arc-Second (30m) Digital Elevation Model (DEM) covering the Dahab region.
Clipped the raster to the administrative boundary and reprojected it to the metric coordinate system WGS 84 / UTM Zone 36N (EPSG:32636) using Bilinear resampling.
Terrain & Hydrological Conditioning:
Applied Fill Sinks (Wang & Liu) algorithm via SAGA tools to eliminate artificial depressions and ensure continuous surface flow routing.
Generated a Hillshade relief layer to enhance 3D topographical visualization.
Drainage Extraction & Basin Delineation:
Computed flow connectivity and extracted Strahler Stream Orders to classify hierarchical channel networks flowing toward the Gulf of Aqaba.
Converted stream channels and Watershed Boundaries into clean vector shapefiles for cartographic styling and spatial analysis.
Cartographic Layout Design:
Produced a publication-ready 300 DPI cartographic layout featuring a metric Zebra coordinate grid, scale bar, elevation hypsometric tinting, and full metadata documentation.
💻 Tools & Data Sources
Software: QGIS (SAGA GIS & GDAL Processing Tools)
Elevation Data: USGS SRTM 1 Arc-Second Global (30m resolution)
Coordinate Reference System: WGS 84 / UTM Zone 36N (EPSG:32636)
👤 Author
Mohamed Elrefaay
GIS & Remote Sensing Specialist | Land Surveyor
LinkedIn Profile (https://linkedin.com/)
GitHub Portfolio (https://github.com/)
