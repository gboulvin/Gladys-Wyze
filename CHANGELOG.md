# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.1.2] - 2026-12-24

### Security

- Runtime dependency `ws` updated to 8.23.4 (GHSA-37g9-w4hg-h9qr: memory exhaustion through unbounded automatic pong replies).

## [1.1.1] - 2026-11-16

### Fixed

- Cameras could not be added from the Discovery screen: Gladys refused their image feature, which had no `min` / `max` ("t_device_feature.min cannot be null"). It now declares `min` / `max` 0, as Gladys requires for a feature without a range.

## [1.1.0] - 2026-10-26

### Changed

- Requires Gladys 5.3.0 or later: the manifest declares search keywords for
  the new catalog of Gladys 5.3.
- Integration SDK 0.16.

## [1.0.1] - 2026-10-22

### Security

- `brace-expansion`, pulled in by ESLint, raised to 5.0.12 against the
  high-severity denial-of-service advisories (GHSA-mh99-v99m-4gvg and
  related). A development tool only: the published image never shipped it.
- The image is rebuilt on the latest `node:24-alpine` (Node.js and Alpine
  security patches); development tools and CI actions up to date.

## [1.0.0] - 2026-10-17

### Added

- Wyze account connection with the developer API key (no two-factor prompt),
  session kept across restarts and refreshed automatically.
- White bulbs, color bulbs and light strips: on/off, brightness, color
  temperature, and color for the color bulbs and light strips.
- Local control of the color bulbs and light strips when "Prefer the local
  connection" is on, with a fallback to the cloud reported as a degraded
  transport badge.
- Indoor and outdoor plugs: on/off.
- Cameras: latest image, motion, power, siren and motion detection (image and
  motion only for the Floodlight Pro, Battery Cam Pro, Cam OG and Pan v4).
- Wyze Sense contact and motion sensors, with their low battery state.
- Transport badge per device: local, cloud, or unreachable when Wyze reports
  the device offline.
- Scene triggers: "Wyze camera event" (event and recognized object filters)
  and "Wyze device online/offline".
- Scene actions: camera siren, camera motion detection, camera image and
  device refresh.
- Dashboard widgets: "Wyze overview" and "Wyze camera".
- Configuration actions: test the connection, synchronize now.
- English, French, German and Spanish texts and documentation.
- `SECURITY.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/gboulvin/Gladys-Wyze/compare/v1.1.2...HEAD
[1.1.2]: https://github.com/gboulvin/Gladys-Wyze/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/gboulvin/Gladys-Wyze/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/gboulvin/Gladys-Wyze/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/gboulvin/Gladys-Wyze/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/gboulvin/Gladys-Wyze/releases/tag/v1.0.0
