# TrackGuard

Music Publishing Metadata Database, Platform Mapper and Post-Export Validator

A single self-contained HTML app for managing a song catalog, mapping it to the three major registration formats, and validating the exports before they go out. Built by Aidann Gruwell, December 1, 2026.

## How to open it

Open `TrackGuard.html` in any modern browser (Chrome, Safari, Firefox, Edge). No install, no server, no account. Your catalog saves in the browser (localStorage) on your device.

## The three stages

1. **Catalog and Entity Database** — Add works, writers, publishers, splits, ISRC/ISWC, and your profile (PRO, territory, publisher info). Import and export the whole catalog as JSON or CSV.
2. **Multi-Platform Export Mapper** — One-click CSV exports mapped to MusicMark EBR (ASCAP, BMI, SOCAN batch registration), The MLC Bulk Work V1.1, and YouTube CMS Audio Composition, plus a cross-platform common-field matrix.
3. **Post-Export Validator and Registry Auditor** — Checks cross-platform parity, paired-field rules, and overclaims against an embedded BMI / The MLC / SoundExchange index, with an Auto-Fix pass and a collaborator outreach drafter. The Overclaims and Disputes Resolution Playbook covers the resolution steps for each registry, and the live portal buttons jump to the real registries to check a work.

## Try it with the sample catalog

Click **Load Sample Demo** in Stage 01 to load three fictional works (Midnight Neon Drive, Velvet Skyline, Golden Hour Echoes). Then open Stage 02 to preview the three export files, and Stage 03 to run the audit. The sample data is fictional demo data, not real registrations.

## What's inside

- 129 CISAC active societies in the PRO dropdowns (plus GMR and NS), 21 territories.
- Dark mode by default with a Light Mode toggle.
- A USB flash drive mascot with a live summary of your catalog.
- Embedded fonts: Dominik (title and paragraphs), Link Magic (data readouts). SaH1Outline is still embedded but no longer used for the title.
- Platform and registry logos recolored to the site pink (#CE2E94).

## Files in this package

- `TrackGuard.html` — the app (main version).
- `TrackGuard_Comic.html` — the same app with a comic book halftone (Ben-Day) dot print texture.
- `README.md` — this file.
- `TrackGuard_Manual.md` — the full user manual and AI development report.

## Notes

- The validator's registry index is an embedded sample. For real registrations, use the live portal buttons in Stage 03 (The MLC Public Work Search, ASCAP / BMI Songview, BMI Repertoire Search, SoundExchange ISRC / SXDirect, ISRC Finder, Spotify Track Search).
- The EBR export has numeric PRO codes for ASCAP, BMI, SOCAN, SESAC, GMR, and NS; other societies export by name.
- Your catalog never leaves your browser. There is no server and no account.
