# OpenDepthMap Public Documentation Guardrails

## Visibility Tier: TIER 3 - PUBLIC ORGANIZATION DOCUMENTATION
- Target remote: `github.com/opendepthmap/docs` (Public).
- This repository houses public-facing user guides, public tech-stack/architecture transparency notes, public CI/test-gate summaries, changelogs, and the Early Alpha issue tracker.

## Hard Boundary Rules
- Never commit closed-source portal implementation code, private hostnames, internal cloud project identifiers, internal admin routes, credentials, or personal workspace notes.
- Keep all documentation free of em dashes (`U+2014`).
- Maintain clear non-navigational, scuba safety, stale-data/dynamic-conditions, use-at-your-own-risk, and release-of-liability notices aligned with [TERMS.md](TERMS.md), plus OpenStreetMap ODbL attribution wherever charts, depths, bottom types, or routes are discussed.

## Changelog & Release Notes Curation
- `CHANGELOG.md` is a **user-facing release notes** document (and feeds the homepage *What's New* panel). Write concise, plain-English, benefit-focused bullets for boaters, divers, makers, and scientists.
- **Include only:** notable user-visible features, meaningful workflow or usability improvements, and bug fixes users notice (aim for 3-6 crisp bullets per release; consolidate multi-step work into one polished bullet per capability).
- **Exclude:** internal refactors, CSS/breakpoint details, test/CI updates, dependency bumps, file paths, component names, `data-testid` hooks, and internal jargon (keep those in private engineering logs and git commits).
- Stage in-progress notes under `## Unreleased` until polished and cut into a versioned release; the homepage snapshot ignores `## Unreleased` and shows only the top 3-5 curated bullets from the latest published release.
- **Release-cut trigger:** Whenever promoting `## Unreleased` to a versioned release in `CHANGELOG.md`, refresh and review the web portal's curated homepage release-notes snapshot before deploying.
