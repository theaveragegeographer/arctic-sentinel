# Data Directory

This directory contains spatial datasets for the Arctic Security Atlas.

## Directory Structure

### `/shapefiles`
Contains ESRI Shapefiles (.shp, .shx, .dbf, .prj) for vector spatial data including:
- Boundaries and borders
- Infrastructure locations
- Military installations
- Shipping routes
- Protected areas

### `/raster`
Contains raster datasets (GeoTIFF, NetCDF, etc.) including:
- Satellite imagery
- Digital elevation models (DEMs)
- Sea ice extent data
- Temperature and climate data

### `/geojson`
Contains GeoJSON format files for web-based mapping and analysis:
- Feature collections
- Point, line, and polygon datasets
- Web-friendly spatial data

### `/raw`
Contains raw, unprocessed spatial data before cleaning and standardization.

## Data Guidelines

- All spatial data should include proper metadata
- Use WGS84 (EPSG:4326) or Arctic-appropriate projections
- Document data sources and acquisition dates
- Include data dictionaries for attribute fields
