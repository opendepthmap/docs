# Changelog

All notable public-facing changes to the OpenDepthMap Early Alpha platform and documentation are summarized here.

## Unreleased

- **Faster Story-First Homepage:** Replaced the heavy startup map on `/` with a lightweight interactive bathymetry showcase, before/after split lens, persona deep-links, and a What's New summary.
- **Unified Right-Hand Map Controls & Source Transparency:** Kept map tools, layer controls, and Low-Tide vs. Raw depth switching in consistent screen positions across every map view, with per-source Base Map and Official Bathymetry toggles, live NOAA crowd tracks, a live Sources indicator, and high-contrast Daylight styling.
- **Clickable Seafloor & Bottom Type Layers:** Added opt-in overlays for NOAA ENC bottom-type codes (`R / S / M / Sh` in plain English), NOAA NCEI multibeam backscatter, USGS/NOAA `usSEABED` grab samples, and New England seafloor habitat layers.
- **Streamlined Planning, Vault & Upload Workflows:** Consolidated top navigation (`Open Data` and `Workspace`), decoupled distance measurement with one-click conversion into planned routes, simplified Private Vault tabs and inline trims, and made sonar log upload drop-first.
- **Safety Warnings & Terms of Use (`/terms`):** Added non-dismissible dive safety and changed-conditions warnings across scuba route planning, offline packs, feature inspection, and a dedicated `/terms` Release of Liability page.

## `0.1.0-alpha` - Early Alpha Preview (`2026-11-26`)

### Highlights
- **Interactive Bathymetry Map:** Explore satellite, dark-ocean, and high-contrast daylight views layered with NOAA BlueTopo, GEBCO ocean relief, seamarks, live tide stations, and a Low-Tide Depth vs. Raw Depth toggle in feet or meters.
- **Multi-Format Sonar Uploads:** Upload GPX, CSV, GeoJSON, NMEA 0183, and IHO B-12 crowdsourced bathymetry logs with automatic CSV depth-unit detection and clear quality checks.
- **Privacy-First Personal Vault:** Every upload stays private by default, with interactive entry/exit trim sliders, custom exclusion boxes, and clean permanent deletion before anything is shared.
- **Trip, Dive & Open Data Workflows:** Plan multi-leg boat trips, dive headings, and offline chart packs, manage waypoints, and export open CC0-1.0 bathymetry in GeoParquet, IHO B-12, or OGC API - Features.
- **Interactive Florida Keys Demo Mode:** Try the full map, vault, upload, and route planner workflows right in your browser using real public-domain NOAA DCDB shipwreck trail tracks with zero sign-in required.
