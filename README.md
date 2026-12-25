# Awesome-Interactive-Geospatial-Mapping

# Top Interactive Geospatial Mapping Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on WebGL/GPU Vector Maps, Large-Scale Spatiotemporal Analytics, Desktop & Cloud GIS, Tile Servers & Spatial Databases*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Interactive Geospatial Mapping**. These platforms and libraries render hardware-accelerated vector and raster maps, visualize millions of GPS trajectories and spatiotemporal points, perform spatial joins and hexagonal H3 indexing, serve PMTiles/MVT vector tiles from object storage, and power enterprise GIS and operational digital twins.

**Examples** include Palantir Map Interface (Gaia / Foundry Map), Mapbox, Esri ArcGIS, CARTO, Felt, Google Maps Platform, TomTom, HERE Technologies, Leaflet, and Kepler.gl (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for GPU-accelerated web mapping & spatiotemporal visualization (`MapLibre GL JS`, `deck.gl`, `Kepler.gl`, `Leaflet`, `OpenLayers`, `CesiumJS`), desktop & enterprise GIS (`QGIS`, `GeoServer`, `GeoNode`, `TerriaJS`), serverless vector tile formats & servers (`PMTiles`, `Martin`, `TileServer GL`, `Tippecanoe`), and spatial databases/engines (`PostGIS`, `Apache Sedona`, `Uber H3`, `GDAL`) — ideal for GIS engineers, geospatial data scientists, mobility teams, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Map Interface (Gaia / Foundry Map)](https://palantir.com)**  
  Operational geospatial intelligence and common operating picture platform fusing live sensor feeds, satellite imagery, vehicle tracks, and ontology objects onto interactive 2D/3D maps.

- **[Mapbox](https://mapbox.com)**  
  Developer-focused location and vector mapping platform offering Mapbox GL SDKs, custom Mapbox Studio cartography, live traffic telemetry, geocoding, and navigation APIs.

- **[Esri ArcGIS (ArcGIS Online & ArcGIS Platform)](https://esri.com)**  
  Enterprise Geographic Information System (GIS) suite providing spatial analytics, 3D scene layers, geocoding, imagery services, and low-code web mapping applications.

- **[CARTO](https://carto.com)**  
  Cloud-native spatial analytics and location intelligence platform running directly on BigQuery, Snowflake, Databricks, and Redshift with `deck.gl`-powered map visualizations.

- **[Felt](https://felt.com)**  
  Modern browser-based collaborative mapping and cloud GIS platform allowing teams to upload massive vector/raster datasets, style layers, and share interactive maps instantly.

- **[Google Maps Platform](https://google.com)**  
  Global cloud mapping APIs offering photorealistic 3D Tiles, Street View, Places search, Routes optimization, and dynamic JavaScript/mobile map SDKs.

- **[TomTom Maps & Location APIs](https://tomtom.com)**  
  Location technology platform delivering vector map tiles, real-time traffic flow, EV routing, Orbis open-data maps, and turn-by-turn navigation SDKs.

- **[HERE Technologies (HERE Platform)](https://here.com)**  
  Enterprise location data and mapping platform specializing in automotive HD maps, fleet routing, indoor positioning, and geospatial analytics.

- **[Foursquare Studio (formerly Unfolded)](https://foursquare.com)**  
  Cloud geospatial analytics and large-scale map visualization platform built by the creators of Kepler.gl for multi-layer H3 and spatiotemporal exploration.

- **[MapTiler Cloud](https://maptiler.com)**  
  Global vector and satellite map tile hosting service built on open-source MapLibre and OpenMapTiles standards with custom map styling and terrain APIs.

## Open-Source GitHub Projects

- **[MapLibre GL JS & MapLibre Native (`maplibre/maplibre-gl-js`)](https://github.com)**  
  BSD-3-Clause community-governed WebGL2 and native iOS/Android GPU-accelerated vector map rendering engine (open-source fork of Mapbox GL JS).

- **[deck.gl (`visgl/deck.gl`)](https://github.com)**  
  MIT-licensed WebGL2/WebGPU-powered large-scale visual exploratory data analysis framework rendering millions of geospatial points, arcs, hexagons, and 3D buildings at 60fps.

- **[Kepler.gl (`keplergl/kepler.gl`)](https://github.com)**  
  MIT-licensed powerful open-source geospatial analysis web application built on `deck.gl` for exploring massive CSV/GeoJSON/Arrow datasets with time-playback filters and H3 aggregation.

- **[Leaflet (`Leaflet/Leaflet`)](https://github.com)**  
  BSD-2-Clause lightweight (~42 KB), mobile-friendly JavaScript library for interactive web maps renowned for simplicity and a massive ecosystem of community plugins.

- **[OpenLayers (`openlayers/openlayers`)](https://github.com)**  
  BSD-2-Clause high-performance, feature-packed JavaScript mapping library supporting arbitrary map projections (PROJ), WMS/WMTS/WFS OGC standards, vector tiles, and GeoTIFFs.

- **[CesiumJS (`CesiumGS/cesium`)](https://github.com)**  
  Apache-2.0 open-source JavaScript library for world-class 3D globes and 2D maps supporting OGC 3D Tiles, terrain elevation, satellite orbits, and CZML time-dynamic visualization.

- **[QGIS (`qgis/QGIS`)](https://github.com)**  
  GPL-2.0 premier open-source desktop Geographic Information System for creating, editing, visualizing, analyzing, and publishing geospatial data across Windows, macOS, and Linux.

- **[PostGIS (`postgis/postgis`)](https://github.com)**  
  GPL-2.0 industry-standard spatial database extender for PostgreSQL adding geographic objects, spatial indexing (GiST/SP-GiST), and hundreds of SQL geometry/geography functions.

- **[PMTiles (`protomaps/PMTiles`)](https://github.com)**  
  BSD-3-Clause cloud-native single-file archive format for tiled vector and raster map data enabling serverless hosting directly on S3, Cloudflare R2, or GCS via HTTP Range Requests.

- **[Martin (`maplibre/martin`)](https://github.com)**  
  MIT/Apache-2.0 blazingly fast tile server written in Rust dynamically generating Mapbox Vector Tiles (MVT) directly from PostGIS tables, PMTiles, and MBTiles.

- **[TileServer GL (`maptiler/tileserver-gl`)](https://github.com)**  
  BSD-2-Clause open-source map server serving both vector and raster tiles with MapLibre GL native server-side rendering and custom styles.

- **[Tippecanoe (`felt/tippecanoe`)](https://github.com)**  
  BSD-2-Clause CLI tool actively maintained by Felt for building fast, multi-zoom vector tilesets (`MBTiles` / `PMTiles`) from massive GeoJSON, FlatGeobuf, and CSV datasets.

- **[GeoServer (`geoserver/geoserver`)](https://github.com)**  
  GPL-2.0 Java-based open-source OGC-compliant server allowing users to share, process, and edit geospatial data via WMS, WFS, WCS, and OGC API Features.

- **[GeoNode (`GeoNode/geonode`)](https://github.com)**  
  GPL-2.0 web-based Geospatial Content Management System (GeoCMS) built on Django, GeoServer, and PostGIS for collaborative map creation and spatial data portals.

- **[TerriaJS (`TerriaJS/terriajs`)](https://github.com)**  
  Apache-2.0 open-source framework built on CesiumJS and Leaflet for building rich 3D/2D federated spatial data portals and national digital twins.

- **[Uber H3 (`uber/h3`)](https://github.com)**  
  Apache-2.0 hexagonal hierarchical geospatial indexing system partitioning the globe into uniform grid cells for fast spatial joins, clustering, and heatmaps.

- **[GDAL / OGR (`OSGeo/gdal`)](https://github.com)**  
  MIT-licensed foundational translator library and CLI suite for raster and vector geospatial data formats powering virtually all open-source and commercial GIS platforms.

### Additional Strong Open-Source Options

- **[Apache Sedona (`apache/sedona`)](https://github.com)** for a distributed cluster computing framework processing petabyte-scale spatial data in Apache Spark, Flink, and Snowflake.
- **[DuckDB Spatial (`duckdb/duckdb-spatial`)](https://github.com)** for running fast, serverless geospatial SQL queries over GeoParquet, GeoJSON, and Shapefiles in-process.
- **[OpenMapTiles (`openmaptiles/openmaptiles`)](https://github.com)** for open-source vector tile schemas and Docker pipelines generating global street maps from OpenStreetMap data.
- **[Lonboard (`developmentseed/lonboard`)](https://github.com)** for a fast Python library visualizing massive GeoArrow/GeoParquet datasets interactively in Jupyter using `deck.gl`.
- **[Valhalla (`valhalla/valhalla`)](https://github.com)** and **[OSRM (`Project-OSRM/osrm-backend`)](https://github.com)** for high-performance open-source routing, isochrone, and turn-by-turn navigation engines over OpenStreetMap.

**Frameworks for building custom systems**: Combine **PostGIS + DuckDB Spatial** (for spatial queries & GeoParquet) with **Tippecanoe + PMTiles + Martin** (for serverless & dynamic vector tiles), **MapLibre GL JS + deck.gl / Kepler.gl** (for 60fps WebGL rendering), and **Uber H3** (for spatial aggregation) for a complete, zero-lock-in geospatial mapping stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
