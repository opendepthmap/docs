# Changelog

All notable public-facing changes to the OpenDepthMap Early Alpha platform and documentation are summarized here.

## `0.1.0-alpha` - Early Alpha Preview (`2026-11-26`)

### Highlights
- **Explore Map (`/explore`):**
  - Satellite imagery (`USGS National Map` layered over cached NOAA NCEI `GEBCO_2024` offshore terrain) set as default basemap alongside Dark Ocean (`GEBCO + OpenFreeMap OSM`) and high-contrast Daylight modes.
  - Color-coded source badges (`External`, `Community`, `Open data`, `Private`) across all layers.
  - Low-Tide Depth (`MLLW`) vs. Raw Depth toggle, global `ft`/`m` display toggle, and on-map geodesic Measure markers with Undo/Reset controls.
  - Live `in view` layer counts, `"Zoom to data"` recovery buttons when zoomed outside data bounds, and a per-layer bottom **Attribute Table** drawer with **In view / All available** scope toggle.
- **Ingestion & Format Compliance (`/upload`):**
  - Supports `GPX`, `GeoJSON`, `CSV`, `NMEA 0183`, plus `IHO B-12 CSB / WIBL` GeoJSON (`depth`, `time`, `timestamp`, `platform.name`/`uniqueID`) and CSV (`LON,LAT,DEPTH,TIME` / `LONGITUDE,LATITUDE,DEPTH_M,TIMESTAMP`).
  - Client-side CSV unit sniffer for the first 4 KiB (`depth_m`, `depth_ft`, `depth_fathoms`, `depth`).
  - Descriptive upload and publish validation against `(0, 0)` coordinates, impossible vessel speeds, flat-line stuck depth logs, duplicate file hashes, and low-quality/over-trimmed tracks.
- **Privacy Vault, Routes, Waypoints & Open Datasets (`/vault`, `/routes`, `/waypoints`, `/datasets`):**
  - Consistent header links (`Explore`, `Upload`, `Plan Route`, `My Vault`, `Waypoints`, `Datasets`, `Help`, `About`) and unified sign-in gates on account features.
  - Entry/exit trim sliders, private exclusion polygons, publish pre-flight quality warnings, and typed-title permanent deletion.
  - GeoParquet 1.1 / IHO B-12 exports and public `OGC API - Features` endpoints (`/ogc/collections/*`).
  - **Ephemeral Client-Side Demo Mode:** Available in all environments (`Try Demo Mode`), seeded with real public-domain NOAA DCDB tracks across the Florida Keys Shipwreck Trail (`USS Spiegel Grove`, `SS Benwood`, `Molasses Reef`, `USCGC Duane`, `USNS Vandenberg`) and running all Vault, Upload, Route Planner, Waypoints, and Settings workflows locally in memory without server persistence.
  - Responsive layout (`320px` minimum width, `1440px` chrome rail, always-visible disclaimer footer) and top-of-page **Early Alpha** notice & issue-reporting banner.
