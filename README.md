![Awesome Interactive Geospatial Mapping Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗺️ Awesome-Interactive-Geospatial-Mapping

## 🌐 Top Interactive Geospatial Mapping Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on WebGL/GPU Vector Maps, Large-Scale Spatiotemporal Analytics, Desktop & Cloud GIS, Tile Servers & Spatial Databases*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Interactive Geospatial Mapping**. These platforms and libraries render hardware-accelerated vector and raster maps, visualize millions of GPS trajectories and spatiotemporal points, perform spatial joins and hexagonal H3 indexing, serve PMTiles/MVT vector tiles from object storage, and power enterprise GIS and operational digital twins.



**Examples** include Palantir Map Interface (Gaia / Foundry Map), Mapbox, Esri ArcGIS, CARTO, Felt, Google Maps Platform, TomTom, HERE Technologies, Leaflet, and Kepler.gl (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for GPU-accelerated web mapping & spatiotemporal visualization (`MapLibre GL JS`, `deck.gl`, `Kepler.gl`, `Leaflet`, `OpenLayers`, `CesiumJS`), desktop & enterprise GIS (`QGIS`, `GeoServer`, `GeoNode`, `TerriaJS`), serverless vector tile formats & servers (`PMTiles`, `Martin`, `TileServer GL`, `Tippecanoe`), and spatial databases/engines (`PostGIS`, `Apache Sedona`, `Uber H3`, `GDAL`) — ideal for GIS engineers, geospatial data scientists, mobility teams, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [🌍 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

## 🌍 Sector Overview & Market Dynamics

The global geospatial analytics and GIS market is estimated at **$108 billion to $117+ billion in 2026** (growing at ~10%–14% CAGR). The sector exhibits a **hybrid market structure**: it is **moderately concentrated at the enterprise core** around established heavyweights like Esri and Google, yet **heavily fragmented across the broader application layer** due to the rise of cloud-native spatial analytics, GeoAI, and specialized vertical solutions.

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Maps Platform](https://google.com)** | Global cloud mapping APIs offering photorealistic 3D Tiles, Street View, Places search, Routes optimization, and dynamic JavaScript/mobile map SDKs. | $7.00 per 1,000 Dynamic Map loads (10,001–100,000 loads/mo) | 10,000 free Dynamic Map loads/month (per-SKU free usage caps) | ~$402.84B annual revenue (Alphabet) |
| **[Palantir Map Interface (Gaia / Foundry Map)](https://palantir.com)** | Operational geospatial intelligence and common operating picture platform fusing live sensor feeds, satellite imagery, vehicle tracks, and ontology objects onto interactive 2D/3D maps. | ~$250,000+/year (enterprise/government contracts) | No public free tier; scoped evaluation/pilot via enterprise sales | ~$4.48B annual revenue (~$490B–$500B market cap) |
| **[Esri ArcGIS (ArcGIS Online & ArcGIS Platform)](https://esri.com)** | Enterprise Geographic Information System (GIS) suite providing spatial analytics, 3D scene layers, geocoding, imagery services, and low-code web mapping applications. | ~$125/user/year (Viewer) / ~$700/user/year (Creator) | 21-day free trial (full cloud GIS access + ~400–500 service credits) | ~$1.3B–$1.5B annual revenue (private) |
| **[TomTom Maps & Location APIs](https://tomtom.com)** | Location technology platform delivering vector map tiles, real-time traffic flow, EV routing, Orbis open-data maps, and turn-by-turn navigation SDKs. | ~$0.08 per 1,000 tile requests; ~$0.50–$6.00 per 1,000 routing/geocoding requests | 50,000 free tile requests/day + 2,500 free non-tile requests/day | ~€555M annual revenue (~€680M market cap) |
| **[HERE Technologies (HERE Platform)](https://here.com)** | Enterprise location data and mapping platform specializing in automotive HD maps, fleet routing, indoor positioning, and geospatial analytics. | Pay-as-you-grow per 1,000 transactions after free monthly quotas | Freemium Base Plan with monthly complimentary transaction quotas per API | ~$400M–$500M+ annual revenue (~$3.1B historical acquisition valuation) |
| **[Mapbox](https://mapbox.com)** | Developer-focused location and vector mapping platform offering Mapbox GL SDKs, custom Mapbox Studio cartography, live traffic telemetry, geocoding, and navigation APIs. | $5.00 per 1,000 Map Loads (50,001–100,000 loads/mo) | 50,000 free Map Loads/month + 100,000 free geocoding/directions requests | ~$93M–$100M+ annual revenue (~$1.3B–$1.8B valuation) |
| **[Foursquare Studio (formerly Unfolded)](https://foursquare.com)** | Cloud geospatial analytics and large-scale map visualization platform built by the creators of Kepler.gl for multi-layer H3 and spatiotemporal exploration. | $25/month (3 GB storage) / $250+/month (5 GB+ with compute) | Free Community Plan with 1 GB cloud storage | ~$57M–$100M+ annual revenue (~$390M peak valuation; acquired by Infillion) |
| **[CARTO](https://carto.com)** | Cloud-native spatial analytics and location intelligence platform running directly on BigQuery, Snowflake, Databricks, and Redshift with `deck.gl`-powered map visualizations. | Enterprise (Small) tier via sales quote (no self-serve monthly tier) | 14-day free trial (full workspace evaluation) | ~$25M–$30M ARR (~$134M–$500M est. valuation; $92M raised) |
| **[Felt](https://felt.com)** | Modern browser-based collaborative mapping and cloud GIS platform allowing teams to upload massive vector/raster datasets, style layers, and share interactive maps instantly. | ~$249/month (Team plan, 3 seats & 25 viewers) | Free Plan capped at 10,000 map views/month (no exports/embeds) | ~$19.5M total funding raised (private, valuation undisclosed) |
| **[MapTiler Cloud](https://maptiler.com)** | Global vector and satellite map tile hosting service built on open-source MapLibre and OpenMapTiles standards with custom map styling and terrain APIs. | $30/month (Flex plan for commercial use) | Free non-commercial plan: 100,000 API requests/mo, 5,000 map sessions, 5 GB storage | ~$3.5M–$6M ARR (~$10M–$30M+ est. valuation; bootstrapped) |



## 💻 Open-Source GitHub Projects

- **[Leaflet (`Leaflet/Leaflet`)](https://github.com/Leaflet/Leaflet)** [![GitHub Repo stars](https://img.shields.io/github/stars/Leaflet/Leaflet?style=social&color=white)](https://github.com/Leaflet/Leaflet/stargazers)  
  BSD-2-Clause lightweight (~42 KB), mobile-friendly JavaScript library for interactive web maps renowned for simplicity and a massive ecosystem of community plugins.

- **[CesiumJS (`CesiumGS/cesium`)](https://github.com/CesiumGS/cesium)** [![GitHub Repo stars](https://img.shields.io/github/stars/CesiumGS/cesium?style=social&color=white)](https://github.com/CesiumGS/cesium/stargazers)  
  Apache-2.0 open-source JavaScript library for world-class 3D globes and 2D maps supporting OGC 3D Tiles, terrain elevation, satellite orbits, and CZML time-dynamic visualization.

- **[QGIS (`qgis/QGIS`)](https://github.com/qgis/QGIS)** [![GitHub Repo stars](https://img.shields.io/github/stars/qgis/QGIS?style=social&color=white)](https://github.com/qgis/QGIS/stargazers)  
  GPL-2.0 premier open-source desktop Geographic Information System for creating, editing, visualizing, analyzing, and publishing geospatial data across Windows, macOS, and Linux.

- **[deck.gl (`visgl/deck.gl`)](https://github.com/visgl/deck.gl)** [![GitHub Repo stars](https://img.shields.io/github/stars/visgl/deck.gl?style=social&color=white)](https://github.com/visgl/deck.gl/stargazers)  
  MIT-licensed WebGL2/WebGPU-powered large-scale visual exploratory data analysis framework rendering millions of geospatial points, arcs, hexagons, and 3D buildings at 60fps.

- **[OpenLayers (`openlayers/openlayers`)](https://github.com/openlayers/openlayers)** [![GitHub Repo stars](https://img.shields.io/github/stars/openlayers/openlayers?style=social&color=white)](https://github.com/openlayers/openlayers/stargazers)  
  BSD-2-Clause high-performance, feature-packed JavaScript mapping library supporting arbitrary map projections (PROJ), WMS/WMTS/WFS OGC standards, vector tiles, and GeoTIFFs.

- **[MapLibre GL JS & MapLibre Native (`maplibre/maplibre-gl-js`)](https://github.com/maplibre/maplibre-gl-js)** [![GitHub Repo stars](https://img.shields.io/github/stars/maplibre/maplibre-gl-js?style=social&color=white)](https://github.com/maplibre/maplibre-gl-js/stargazers)  
  BSD-3-Clause community-governed WebGL2 and native iOS/Android GPU-accelerated vector map rendering engine (open-source fork of Mapbox GL JS).

- **[Kepler.gl (`keplergl/kepler.gl`)](https://github.com/keplergl/kepler.gl)** [![GitHub Repo stars](https://img.shields.io/github/stars/keplergl/kepler.gl?style=social&color=white)](https://github.com/keplergl/kepler.gl/stargazers)  
  MIT-licensed powerful open-source geospatial analysis web application built on `deck.gl` for exploring massive CSV/GeoJSON/Arrow datasets with time-playback filters and H3 aggregation.

- **[Turf.js (`Turfjs/turf`)](https://github.com/Turfjs/turf)** [![GitHub Repo stars](https://img.shields.io/github/stars/Turfjs/turf?style=social&color=white)](https://github.com/Turfjs/turf/stargazers)  
  MIT-licensed modular geospatial analysis engine in JavaScript for spatial joins, buffers, intersections, and GeoJSON processing in the browser and Node.js.

- **[OSRM (`Project-OSRM/osrm-backend`)](https://github.com/Project-OSRM/osrm-backend)** [![GitHub Repo stars](https://img.shields.io/github/stars/Project-OSRM/osrm-backend?style=social&color=white)](https://github.com/Project-OSRM/osrm-backend/stargazers)  
  BSD-2-Clause high-performance C++ routing engine for shortest paths, distance matrices, and turn-by-turn navigation over OpenStreetMap data.

- **[Folium (`python-visualization/folium`)](https://github.com/python-visualization/folium)** [![GitHub Repo stars](https://img.shields.io/github/stars/python-visualization/folium?style=social&color=white)](https://github.com/python-visualization/folium/stargazers)  
  MIT-licensed Python library bridging pandas/GeoPandas data manipulation with Leaflet.js interactive web maps.

- **[Uber H3 (`uber/h3`)](https://github.com/uber/h3)** [![GitHub Repo stars](https://img.shields.io/github/stars/uber/h3?style=social&color=white)](https://github.com/uber/h3/stargazers)  
  Apache-2.0 hexagonal hierarchical geospatial indexing system partitioning the globe into uniform grid cells for fast spatial joins, clustering, and heatmaps.

- **[Valhalla (`valhalla/valhalla`)](https://github.com/valhalla/valhalla)** [![GitHub Repo stars](https://img.shields.io/github/stars/valhalla/valhalla?style=social&color=white)](https://github.com/valhalla/valhalla/stargazers)  
  MIT-licensed open-source routing engine supporting multimodal navigation, isochrones, elevation-aware routing, and tiled road graphs over OpenStreetMap.

- **[GDAL / OGR (`OSGeo/gdal`)](https://github.com/OSGeo/gdal)** [![GitHub Repo stars](https://img.shields.io/github/stars/OSGeo/gdal?style=social&color=white)](https://github.com/OSGeo/gdal/stargazers)  
  MIT-licensed foundational translator library and CLI suite for raster and vector geospatial data formats powering virtually all open-source and commercial GIS platforms.

- **[GeoPandas (`geopandas/geopandas`)](https://github.com/geopandas/geopandas)** [![GitHub Repo stars](https://img.shields.io/github/stars/geopandas/geopandas?style=social&color=white)](https://github.com/geopandas/geopandas/stargazers)  
  BSD-3-Clause Python library extending pandas datatypes to allow spatial operations on geometric types with Shapely, Pyogrio, and Matplotlib.

- **[GeoServer (`geoserver/geoserver`)](https://github.com/geoserver/geoserver)** [![GitHub Repo stars](https://img.shields.io/github/stars/geoserver/geoserver?style=social&color=white)](https://github.com/geoserver/geoserver/stargazers)  
  GPL-2.0 Java-based open-source OGC-compliant server allowing users to share, process, and edit geospatial data via WMS, WFS, WCS, and OGC API Features.

- **[Martin (`maplibre/martin`)](https://github.com/maplibre/martin)** [![GitHub Repo stars](https://img.shields.io/github/stars/maplibre/martin?style=social&color=white)](https://github.com/maplibre/martin/stargazers)  
  MIT/Apache-2.0 blazingly fast tile server written in Rust dynamically generating Mapbox Vector Tiles (MVT) directly from PostGIS tables, PMTiles, and MBTiles.

- **[PMTiles (`protomaps/PMTiles`)](https://github.com/protomaps/PMTiles)** [![GitHub Repo stars](https://img.shields.io/github/stars/protomaps/PMTiles?style=social&color=white)](https://github.com/protomaps/PMTiles/stargazers)  
  BSD-3-Clause cloud-native single-file archive format for tiled vector and raster map data enabling serverless hosting directly on S3, Cloudflare R2, or GCS via HTTP Range Requests.

- **[OpenMapTiles (`openmaptiles/openmaptiles`)](https://github.com/openmaptiles/openmaptiles)** [![GitHub Repo stars](https://img.shields.io/github/stars/openmaptiles/openmaptiles?style=social&color=white)](https://github.com/openmaptiles/openmaptiles/stargazers)  
  BSD-3-Clause open-source vector tile schemas and Docker pipelines generating global street maps from OpenStreetMap data.

- **[TileServer GL (`maptiler/tileserver-gl`)](https://github.com/maptiler/tileserver-gl)** [![GitHub Repo stars](https://img.shields.io/github/stars/maptiler/tileserver-gl?style=social&color=white)](https://github.com/maptiler/tileserver-gl/stargazers)  
  BSD-2-Clause open-source map server serving both vector and raster tiles with MapLibre GL native server-side rendering and custom styles.

- **[Apache Sedona (`apache/sedona`)](https://github.com/apache/sedona)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/sedona?style=social&color=white)](https://github.com/apache/sedona/stargazers)  
  Apache-2.0 distributed cluster computing framework processing petabyte-scale spatial data in Apache Spark, Flink, and Snowflake.

- **[PostGIS (`postgis/postgis`)](https://github.com/postgis/postgis)** [![GitHub Repo stars](https://img.shields.io/github/stars/postgis/postgis?style=social&color=white)](https://github.com/postgis/postgis/stargazers)  
  GPL-2.0 industry-standard spatial database extender for PostgreSQL adding geographic objects, spatial indexing (GiST/SP-GiST), and hundreds of SQL geometry/geography functions.

- **[GeoNode (`GeoNode/geonode`)](https://github.com/GeoNode/geonode)** [![GitHub Repo stars](https://img.shields.io/github/stars/GeoNode/geonode?style=social&color=white)](https://github.com/GeoNode/geonode/stargazers)  
  GPL-2.0 web-based Geospatial Content Management System (GeoCMS) built on Django, GeoServer, and PostGIS for collaborative map creation and spatial data portals.

- **[Tippecanoe (`felt/tippecanoe`)](https://github.com/felt/tippecanoe)** [![GitHub Repo stars](https://img.shields.io/github/stars/felt/tippecanoe?style=social&color=white)](https://github.com/felt/tippecanoe/stargazers)  
  BSD-2-Clause CLI tool actively maintained by Felt for building fast, multi-zoom vector tilesets (`MBTiles` / `PMTiles`) from massive GeoJSON, FlatGeobuf, and CSV datasets.

- **[TerriaJS (`TerriaJS/terriajs`)](https://github.com/TerriaJS/terriajs)** [![GitHub Repo stars](https://img.shields.io/github/stars/TerriaJS/terriajs?style=social&color=white)](https://github.com/TerriaJS/terriajs/stargazers)  
  Apache-2.0 open-source framework built on CesiumJS and Leaflet for building rich 3D/2D federated spatial data portals and national digital twins.

- **[Lonboard (`developmentseed/lonboard`)](https://github.com/developmentseed/lonboard)** [![GitHub Repo stars](https://img.shields.io/github/stars/developmentseed/lonboard?style=social&color=white)](https://github.com/developmentseed/lonboard/stargazers)  
  MIT-licensed fast Python library visualizing massive GeoArrow/GeoParquet datasets interactively in Jupyter using `deck.gl`.

- **[DuckDB Spatial (`duckdb/duckdb-spatial`)](https://github.com/duckdb/duckdb-spatial)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb-spatial?style=social&color=white)](https://github.com/duckdb/duckdb-spatial/stargazers)  
  MIT-licensed extension for running fast, serverless geospatial SQL queries over GeoParquet, GeoJSON, and Shapefiles in-process.

**Frameworks for building custom systems**: Combine **PostGIS + DuckDB Spatial** (for spatial queries & GeoParquet) with **Tippecanoe + PMTiles + Martin** (for serverless & dynamic vector tiles), **MapLibre GL JS + deck.gl / Kepler.gl** (for 60fps WebGL rendering), and **Uber H3** (for spatial aggregation) for a complete, zero-lock-in geospatial mapping stack.

## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

## 💖 Support

Thank you for checking out **Awesome-Interactive-Geospatial-Mapping**! 🙏 If you find this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with fellow GIS engineers, geospatial data scientists, and developers
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Interactive-Geospatial-Mapping&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Interactive-Geospatial-Mapping&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Interactive-Geospatial-Mapping&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Interactive-Geospatial-Mapping&type=date&legend=top-left)

## ⚠️ Disclaimer

This list is curated for informational purposes. Pricing, free tier limits, company valuations, and repository Stars_Counts are subject to change over time.
