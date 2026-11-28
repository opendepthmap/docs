# CI/CD & Automated Test Gates

This page documents every automated build, quality, architecture, database, browser, and security check enforced against the OpenDepthMap web portal before changes ship, alongside what is **not** yet covered by human testing in Early Alpha.

---

## 1. Automated Verification Gates

| Gate Category | Tool / Suite | What It Verifies |
| :--- | :--- | :--- |
| **Compiler & Code Hygiene** | `dotnet build` (`0` warnings policy), `dotnet format --verify-no-changes`, `tsc --noEmit` | Zero compiler warnings, nullable reference safety, strict TypeScript typechecking, consistent formatting. |
| **Architecture & Schema Isolation** | `ArchitectureTests` (NetArchTest + custom Roslyn analyzer) | Enforces strict module boundaries across all 7 domain modules, blocks cross-schema SQL `JOIN`/`FROM`/`REFERENCES`/`AddForeignKey`, checks for hardcoded credentials, and asserts `openapi-v1.yaml` route and explicit auth policy parity. |
| **Hydrographic Math Oracle** | `GoldenEvals` | Deterministic regression verification of sound velocity math, NED lever-arm depth reductions, QARTOD QC spike flagging, tide reduction, and privacy trimming invariants. |
| **Parser & Quality Unit Tests** | `UnitTests` | Tests `GPX`, `GeoJSON`, `CSV`, `NMEA 0183`, and `IHO B-12 CSB / WIBL` parsers, junk-upload detection rules, GeoParquet 1.1 spatial outputs via DuckDB Spatial, filename sanitization, and storage preconditions. |
| **Database & End-to-End API Integration** | `IntegrationTests` against `PostGIS 16-3.4` + HTTP GCS emulator | Exercises full upload signed-URL PUT -> ingestion -> QARTOD QC -> privacy redaction -> publish/unpublish/hard deletion -> OGC API -> routes -> offline packs -> exports against real PostGIS geometry queries. |
| **Frontend UI Tests** | `Vitest` + React Testing Library | Tests unit conversions (`ft`/`m`), auth-gate consistency, CSV unit sniffing, S-57 bottom-type translation, uPlot depth profile drawer behavior, Explore search/layer status/attribute table filtering, vault privacy workflows, route/waypoint validation, and strict CSP host parity. |
| **Browser E2E Tests** | `Playwright` (headless Chromium) | Drives real multi-page flows and an interactive controls matrix across hero datum/unit switching, Explore layer/seafloor/inspect/measure/mobile viewport checks, OAuth `return_url` hardening, route planning with scuba safety warnings, `/terms`, waypoints, API key management, and vault publish/delete workflows with zero console or CSP errors. |
| **Supply-Chain & Secrets Scans** | `dotnet list --vulnerable --include-transitive`, `npm audit`, `Gitleaks`, `Trivy`, `Redocly CLI` | Blocks known vulnerable packages (`HIGH`/`CRITICAL`), commits containing secrets, license violations, and invalid OpenAPI schema changes in `opendepthmap/protocols`. |

---

## 2. Production Seeding Policy

Seeded sample coastal/lake demo data is strictly restricted to local development tooling (`DOTNET_ENVIRONMENT=Development`). Production environments refuse dev data seeding outright so public charts only display real community submissions and official third-party layers (`NOAA`, `USGS`, `EMODnet`, `NH GRANIT`, `OpenStreetMap`).

---

## 3. What Automated Tests Do Not Cover Yet (Early Alpha)

Passing CI and E2E gates means core math, APIs, security isolation, and happy-path browser flows work in controlled environments, **not** that the software has been exhaustively field-tested by humans. Gaps we are actively seeking feedback on during `v0.1.0-alpha`:

- Diverse real-world chartplotter and WIBL logger exports across firmware versions and non-standard CSV/GPX quirks.
- Mobile Safari, Android Chrome, tablet landscape, and ultrawide layout edge cases under slow or flaky dockside cellular networks.
- Live external tile-server throttling/outages (`USGS`, `NOAA`, `EMODnet`, `NH GRANIT`) across different regions of the world.
- Complex multi-session workflows with large survey archives (`50-250 MiB` logs).

Notice something broken or confusing? Please [file an issue on GitHub](https://github.com/opendepthmap/docs/issues/new/choose).
