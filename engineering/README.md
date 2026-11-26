# OpenDepthMap Engineering & Architecture Transparency

## Open Standards & Data, Closed Portal Hosting

OpenDepthMap follows an open-standards, open-data, and open-hardware model while keeping the hosted multi-tenant web portal source code private:

- **Open in Public Repos:** Wire protocols, OpenAPI specs, GeoParquet & IHO B-12 schemas, synthetic test fixtures ([opendepthmap/protocols](https://github.com/opendepthmap/protocols)), open hardware CAD/BOM/firmware ([opendepthmap/hardware](https://github.com/opendepthmap/hardware)), and public user/engineering documentation ([opendepthmap/docs](https://github.com/opendepthmap/docs)).
- **Closed Source:** Hosted cloud backend, web frontend, deployment scripts, and internal operational tooling.

Publishing engineering architecture notes and CI test-gate details openly gives divers, scientists, and contributors transparency into how data accuracy, privacy guarantees, and security boundaries work without exposing operational infrastructure.

---

## Tech Stack Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Backend API & Worker** | `.NET 10 LTS` (Modular Monolith) | Minimal API host and async background worker across 7 strictly isolated module schemas (`Identity`, `Ingestion`, `Hydrography`, `Privacy`, `Catalog`, `Routing`, `Export`). |
| **Spatial Database** | `PostgreSQL 16` + `PostGIS 3.4` | Authoritative geometry storage, spatial indexing, track/sounding projections, and per-module isolated tables. |
| **Analytical Storage** | `DuckDB` + `DuckDB Spatial` | Generating and reading GeoParquet 1.1 sounding archives in a locked-down sandbox (`enable_external_access = false`, allowed work directory isolation). |
| **Vector Tiles & Offline Packs** | `H3` + `PMTiles` | Region-sharded vector map tiles and user-generated offline chart packs for vessels and mobile workflows. |
| **Web Frontend** | `React`, `TypeScript`, `Vite`, `Tailwind CSS`, `TanStack Query` | Responsive SPA (`320px` mobile to `1440px` ultrawide rail, full-bleed map canvases) with OpenAPI-generated TypeScript types. |
| **Mapping & Charts** | `MapLibre GL JS`, `Terra Draw`, `uPlot` | WebGL dark-water & satellite bathymetry rendering, route/exclusion polygon drawing, and interactive depth-vs-distance profiles. |

---

## Hydrographic & Scientific Pipeline

1. **Zero Silent Datum Mixing:** Raw transducer depths (`UNREDUCED`), ocean/estuary tide-adjusted depths (`MLLW` / NOAA CO-OPS), and inland freshwater lake depths (`LOCAL_LAKE`) remain cleanly labeled across storage, API responses, maps, and exports.
2. **Versioned Vessel Calibrations:** Draft offsets (`Below Transducer` vs. `Below Waterline`), assumed sound speed, and sensor geometry offsets are stored as effective-dated revisions so older trips are never silently corrupted when equipment changes.
3. **QARTOD Quality Control:** Automated spike and range tests tag pings with standard QARTOD QC flags (`1` Good, `3` Suspect, `4` Bad). Bad pings remain inspectable by the owner in their Private Vault profile chart while being excluded from public soundings.
4. **Input Validation Gates:** Parsers and ingestion validators reject Null Island `(0, 0)` points, invalid coordinates, extreme out-of-range depths, flat-line sensor lockups, impossible vessel speeds, and duplicate file hashes before tracks ever enter storage long-term.

---

## Privacy & Security Architecture

- **Private-vs-Public Projection Isolation:** Unshared tracks live in private schemas and raw archive buckets. Publishing writes strictly scrubbed `public_geom` and `public_bbox` projections after applying entry/exit trim sliders and active redaction exclusion polygons.
- **Timestamp & Identifier Anonymization:** Whenever entry/exit trimming is used, public start/end timestamps are quantized to 15-minute UTC intervals and owner-only trimmed ping counts are omitted. Public GeoJSON, GeoParquet, and OGC outputs replace real vessel names and device UUIDs with a salted per-track pseudonym UUID.
- **Scoped Key Separation:**
  - Interactive browser sessions use HTTP-only auth cookies plus mandatory `X-Requested-With` CSRF protection on mutations.
  - **Personal API keys** (`odm_usr_*`) support user-chosen read/export scopes.
  - **Device API keys** (`odm_dev_*`) are strictly write-only for automated field loggers and cannot read tracks, routes, or private exclusion boxes from your vault.
- **Recent Re-Authentication for Account Deletion:** Destructive account deletion requires confirming your display name and passing a recent OAuth re-authentication check (`<= 10 minutes`), then deletes stored archives and invalidates public tile regions.

---

## Third-Party Software & Data Attributions

The live web portal maintains an `/about#attributions` summary and serves full machine-generated license notices at `/third-party-notices.txt`:

- **Bundled Frontend & Fonts (Permissive OSS & OFL):** `MapLibre GL JS` (`BSD-3-Clause`), `PMTiles` (`BSD-3-Clause`), `React` & `React Router` (`MIT`), `TanStack Query` (`MIT`), `Terra Draw` (`MIT`), `uPlot` (`MIT`), `Lucide Icons` (`ISC`), and bundled `Inter` + `JetBrains Mono` fonts (`SIL OFL-1.1`). Zero copyleft dependencies are bundled into client assets.
- **Backend & Spatial Tooling:** `.NET 10` / `ASP.NET Core` / `EF Core` (`MIT`), `PostgreSQL` & `Npgsql` (`PostgreSQL License`), `PostGIS` (`GPL-2.0+` server-side database extension), `NetTopologySuite` (`BSD-3-Clause`), `DuckDB` & `DuckDB Spatial` (`MIT`), `H3` (`MIT` / `Apache-2.0`), and `Tippecanoe` (`BSD-2-Clause`).
- **Public Geospatial Data & Basemap Providers:** OpenStreetMap contributors (`ODbL 1.0`) & OpenFreeMap vector tiles, GEBCO Compilation Group & NOAA NCEI `GEBCO_2024` shaded relief basemap, EMODnet Bathymetry Consortium (`CC-BY 4.0`), NOAA (`BlueTopo`, `NCEI BAG`, `NCEI / IHO DCDB Crowdsourced Bathymetry` via AWS Open Data Registry including *International SeaKeepers Society* and *AquaMap* demo tracks, `CO-OPS`, `NDBC`, `NCDS`, `Florida Keys National Marine Sanctuary`), USGS National Map Imagery (`Public Domain`), and NH GRANIT / NHDES (`Public`).
