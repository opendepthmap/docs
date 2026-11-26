# OpenDepthMap Documentation & Alpha Tracker

> **Early Alpha (`v0.1.0-alpha`):** OpenDepthMap is in active early development and has not yet undergone broad field testing on the water. Expect rough edges and bugs. If you hit an issue, please [report it on GitHub](https://github.com/opendepthmap/docs/issues/new/choose).

OpenDepthMap combines open geospatial standards, open hardware, and a privacy-first bathymetric web portal for recreational divers, boaters, anglers, DIY makers, and marine scientists.

While the hosted web portal codebase remains private, this repository publishes complete user documentation, transparent architecture and quality-pipeline notes, automated CI/test-gate coverage, and a public issue tracker.

## Contents

- **[User Guide](user-guide/README.md):** Exploring layers, basemaps, datums, attribute tables, uploading sonar logs (including IHO B-12 / WIBL), using the Private Vault, planning routes, and consuming open datasets.
- **[Engineering & Tech Stack Overview](engineering/README.md):** How the platform works under the hood, vertical datum and tide-reduction guarantees, privacy isolation, and security key separation.
- **[CI/CD & Automated Test Gates](engineering/ci-and-test-gates.md):** Exact automated compiler, architecture, scientific, database, browser, and security checks run on every change, plus what is not yet field-tested.
- **[Changelog](CHANGELOG.md):** Release notes starting with `0.1.0-alpha`.

## Related Open Repositories

- **[opendepthmap/protocols](https://github.com/opendepthmap/protocols):** OpenAPI v1 schemas, GeoParquet / IHO B-12 CSB / OGC API contracts, and sanitized synthetic sonar fixtures.
- **[opendepthmap/hardware](https://github.com/opendepthmap/hardware):** Open-source hardware designs, CAD/STL files, bills of materials, and embedded firmware for Phase 2/3 survey units.
- **[GitHub Discussions](https://github.com/orgs/opendepthmap/discussions):** Community questions, build logs, and mapping ideas.
- **[Security Policy](https://github.com/opendepthmap/.github/blob/main/SECURITY.md):** Private vulnerability reporting instructions.

## Non-Navigational Disclaimer

Supplemental bathymetric reference only. Not certified for primary marine navigation; always consult official NOAA or IHO nautical charts. Map land and shoreline data derived from OpenStreetMap follows ODbL 1.0 (Map data © OpenStreetMap contributors).
