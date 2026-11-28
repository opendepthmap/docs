# OpenDepthMap User Guide (`v0.1.0-alpha`)

This guide walks through every workflow in the OpenDepthMap web portal. Primary navigation (`Explore`, `Open Data`, `Workspace` for `Plan Route` / `Waypoints` / `My Vault`, `+ Upload`, and `?` for `Help` / `About` / `Privacy` / `Security` / `Terms & Liability`) stays visible in the top bar; signing in is only required for features that save or modify personal data.

Browsing maps and downloading open datasets never requires an account.

### Exploring Without an Account: Ephemeral Demo Mode
- On `/signin` or any signed-out gate card (`/upload`, `/routes`, `/vault`, `/waypoints`, `/settings`), click **Try Demo Mode** (or **Explore with Demo Mode**) to start an ephemeral in-browser session.
- Demo Mode is seeded with real public-domain tracks from the [NOAA NCEI / IHO DCDB Crowdsourced Bathymetry (CSB)](https://www.ncei.noaa.gov/products/crowdsourced-bathymetry) archive on [AWS Open Data Registry (`noaa-dcdb-bathymetry-pds`)](https://registry.opendata.aws/noaa-dcdb-bathymetry/) alongside wreck sites documented by the [Florida Keys National Marine Sanctuary Shipwreck Trail](https://floridakeys.noaa.gov/shipwrecktrail/welcome.html):
  - **Key Largo:** *International SeaKeepers Society* (`Diversion`) and *AquaMap* (`Aventura`) passes near *USS Spiegel Grove*, *SS Benwood*, *Molasses Reef*, and *USCGC Duane*.
  - **Key West:** *International SeaKeepers Society* (`MV Duchess`) pass along the reef edge near *USNS General Hoyt S. Vandenberg*.
- Click **Data Sources** in the persistent **Demo Mode** banner at any time to inspect provider/vessel attribution, see suggested workflows for each track, or download the raw NOAA CSV files directly to test uploading an IHO B-12 CSB log on `/upload`.
- Uploads, route edits, waypoints, redaction zones, and publish toggles stay strictly in browser tab memory and are **never sent to or saved on OpenDepthMap servers**; signing out, refreshing after exiting, or clicking **Exit Demo** resets everything cleanly.

---

## 1. Exploring the Map (`/explore`)

The interactive map opens with the **Layers** drawer on the right side of the screen (across `/explore`, `/routes`, `/vault`, and `/waypoints`), a **Low-Tide Depth | Raw Depth** toggle at top-right, live cursor coordinates and active **Sources (N)** readout at bottom-left, and a left-hand **Search / Inspect / Measure** rail.

### Basemaps & Layer Sources
- **Basemaps:** `Satellite` (USGS National Map Imagery, default first option), `Dark Ocean` (GEBCO shaded relief + land vectors), and `Daylight` (high-contrast deck mode), plus an expandable **Customize Base Sources** toggle to mix individual layers.
- **Seafloor & Bottom Type (Opt-In):** Expand **3. Seafloor & Bottom Type** in the Layers drawer to inspect NOAA ENC bottom-type codes (`R`, `S`, `M`, `Sh` translated into plain English), NOAA NCEI multibeam acoustic backscatter, USGS / NOAA `usSEABED` sediment grab samples, and Northeast Ocean Data Portal seafloor habitat layers.
- **Source Badges:** Every overlay displays a color-coded source badge or symbology swatch so you know where data originates:
  - `External`: Streamed directly from third-party hydrographic agencies (NOAA BlueTopo, NOAA NCEI BAG Hillshade & Backscatter, NOAA/IHO DCDB Crowd Tracks, NOAA ENC `SBDARE`, USGS `usSEABED`, NOAA NCDS Charts, EMODnet Bathymetry, Northeast Ocean Data Portal, NOAA CO-OPS/NDBC live stations, NH GRANIT Inland Lakes).
  - `Community`: Anonymized depth surveys and waypoints contributed under `CC0-1.0` and hosted by OpenDepthMap.
  - `Open data`: Public OpenStreetMap/NOAA reference layers (seamarks, boat ramps, wrecks, MPAs, shipping fairways) packaged by OpenDepthMap.
  - `Private`: Tracks visible only to your signed-in account.

### Depth Modes, Units & Tools
- **Low-Tide Depth (MLLW) vs. Raw Depth:** Switch between tide-adjusted low-water chart depths (`MLLW` / `LOCAL_LAKE`) and unadjusted raw transducer measurements. Clicking any sounding or bottom-type point opens the Inspector with plain-English readouts and an expandable **Technical & Scientific Details** panel (`QARTOD` flag, `TVU/THU`, IHO order, tide station ID, H3 cell, or S-57 `NATSUR` code), plus an opt-in **View Depth Profile Chart** button.
- **`ft` / `m` Toggle:** Instantly converts all depths, depth legends, scale bars, chart axes, distances, and form inputs between imperial and metric units.
- **Measure Tool:** Click **Measure** or the ruler icon on the map to place waypoints on the chart, inspect geodesic leg distances and true bearings from the floating bottom HUD, **Undo** or **Clear** points, or click **Turn into Route** to jump directly into the Route Planner with those legs.

### Layer Discovery: In-View Counts, Zoom to Data & Attribute Table
- **In-View Counts & Hints:** Active queryable layers show live feature counts (`N in view`). If you are zoomed into an area with no data for that layer (for example, outside New Hampshire at zoom < 9 for `NH GRANIT`, or in an unmapped harbor for `Community Surveys`), an inline callout lets you click **Zoom to data** (or **Zoom to NH lakes** / **Zoom to US coast** / **Preview Florida Keys Demo Tracks**) to jump directly to available features.
- **Per-Layer Attribute Table:** Click the table icon next to supported layers (`Depth Contours`, `Community Soundings`, `Community Dive Sites & Waypoints`, `Live NOAA Tide & Buoy Stations`, `NH Inland Lake Bathymetry`, `Bottom Type Codes`, `Seafloor Grab Samples`) to open a bottom table drawer with text filtering and sortable columns.

---

## 2. Uploading Sonar Logs (`/upload`)

1. Sign in via Google or GitHub (passwordless OAuth). Every uploaded file lands in your **Private Vault** first and stays invisible to everyone else unless you explicitly publish it later.
2. **Select or Register a Boat / Sonar Unit:** Record whether your unit measures **Below Transducer** or **Below Waterline**, plus draft offset and optional sensor lever-arm offsets. Offsets automatically convert between `ft` and `m` to match your active unit toggle.
3. **Upload a Supported File (`<= 250 MiB`):**
   - `GPX` (`.gpx`, including Garmin depth extensions)
   - `GeoJSON` (`.geojson`, including **IHO B-12 CSB / WIBL** exports using `"depth"` and `"time"` / `"timestamp"` alongside `"platform.name"` / `"uniqueID"`)
   - `CSV` (`.csv`, auto-sniffs the first 4 KiB for `depth_m`, `depth_ft`, `depth_fathoms`, and generic `depth`; supports both `recorded_at_utc` and WIBL/IHO B-12 `LON,LAT,DEPTH,TIME` or `LONGITUDE,LATITUDE,DEPTH_M,TIMESTAMP` headers)
   - `NMEA 0183` (`.nmea` with checksum verification, preferring `SDDPT` over `SDDBT`)

### Automatic Upload Quality Checks
To prevent accidental junk, corrupted logs, or invalid uploads from entering your vault or the public map, ingestion runs strict automated validation and surfaces descriptive error messages if a file is rejected:
- **Coordinate Validation:** Rejects out-of-range latitude/longitude and Null Island `(0, 0)` coordinates.
- **Depth Bounds:** Rejects logs where more than 20% of depths fall outside realistic shallow-to-bathyal water bounds.
- **Impossible Vessel Speed:** Rejects broken timestamps or GPS teleports exceeding `35 m/s` sustained or single jumps over `500 m` at `> 250 m/s`.
- **Flat-Line Depth Detection:** Rejects simulated or stuck-sensor files of 20+ pings with identical depth readings.
- **Duplicate File Guard & Quotas:** Prevents re-uploading the exact same file hash while the track already exists in your vault (deleting the track lets you re-upload it) and enforces daily per-user upload limits.

---

## 3. Private Vault & Privacy Controls (`/vault`)

- **Inspect Profiles & Stations:** View each private track on the map alongside its depth profile chart (showing QARTOD-flagged spikes in red), tide adjustment source, and nearby NOAA stations. Recalibrate any track immediately if you update your boat's draft or calibration revision.
- **Hide Home Docks & Sensitive Spots:**
  - Drag the **Start Trim** and **End Trim** sliders to erase shoreline launches or home dock approaches before sharing.
  - Draw **Private Exclusion Polygons** on the map; any published track overlapping a new or updated exclusion box is automatically re-scrubbed.
- **Quality-Gated CC0-1.0 Publishing:**
  - Tracks must have at least **5 surviving valid soundings** after trimming/redaction and **no more than 30% QARTOD Bad soundings** before publishing. A pre-flight banner warns if spikes or trims block publishing.
  - After accepting `CC0-1.0` contributor terms once, publish any track or unpublish it back to private at any time.
- **Hard Deletion:** Deleting a track (confirming by typing its exact title) permanently removes database rows, stored archive files, and invalidates derived public map tiles.

---

## 4. Route Planner, Waypoints & Open Datasets

- **Route & Transect Planner (`/routes`):** Sign in to draw multi-leg routes on the map for Scuba Dive, Kayak, Boat Trip, or Survey Transect presets. View true & magnetic compass bearings (with declination), leg distances, travel time estimates, cross-track comparison against recorded tracks, and generate offline **PMTiles** chart packs (up to `10,000 km^2`). Choosing **Scuba Dive** displays a prominent safety reminder never to rely on OpenDepthMap for underwater navigation or dive safety.
- **Dive Sites & Waypoints (`/waypoints`):** Sign in to drop GPS pins for reefs, wrecks, boat ramps, and hazards with depth/temperature notes, keeping them private or sharing under `CC0-1.0`.
- **Open Data (`/datasets`):** Publicly accessible without login. Export GeoParquet 1.1 or IHO B-12 CSB archives by bounding box (or sync from your current map view), or connect QGIS, DuckDB, and GDAL directly to `/ogc/collections/{public-tracks|public-soundings|public-waypoints}/items`.

---

## Safety Notice, Dynamic Conditions & Release of Liability

**Use strictly at your own risk.** OpenDepthMap is supplemental reference only and is **NOT certified for primary marine navigation or scuba dive safety**. Real-world depths, shoals, bottom composition, obstructions, tides, and currents may be **very different** from what is displayed due to changes since data was captured, sensor or processing errors, or service outages. Always rely on official NOAA/IHO charts, certified dive training, live conditions, and standard primary marine/scuba equipment. See the full **[Terms of Use, Safety Disclaimer & Release of Liability](../TERMS.md)** (available in the portal at `/terms`).
