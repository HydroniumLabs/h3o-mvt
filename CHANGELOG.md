# Changelog

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Possible sections are:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

<!-- next-header -->
## [Unreleased] - ReleaseDate

## [0.4.3] - 2026-12-22

### Changed

- bump `h3o` to 0.12

### Changed

- bump `geo` to 0.34

## [0.4.1] - 2026-08-29

### Changed

- bump `h3o` to 0.11

## [0.4.0] - 2026-07-11

### Added

- add a new `render_to_geom` call. This is helpful if you need to apply some
  postprocessing on the resulting geometry before the MVT serialization (and/or
  if you need a custom MVT serialization).

### Changed

- add an optional parameter to `TileID::cells` to override the padding applied
  (pass `None` to preserve the old behavior)

## [0.3.10] - 2026-05-24

### Changed

- bump `h3o` to 0.10

## [0.3.9] - 2026-05-02

### Changed

- bump `geo` to 0.33
- bump `criterion` to 0.8
- bump `geozero` to 0.15
- bump `geojson` to 1.0

## [0.3.8] - 2025-12-05

### Changed

- bump `geo` to 0.32

## [0.3.7] - 2025-09-02

### Changed

- bump `geo` to 0.31

## [0.3.6] - 2025-08-19

### Changed

- bump `criterion` to 0.7
- bump `h3o` to 0.9
- bump to 2024 edition

## [0.3.5] - 2025-03-31

### Changed

- bump deps

## [0.3.4] - 2024-11-15

### Changed

- bump `h3o` to 0.7

## [0.3.3] - 2024-10-10

### Fixed

- fix performance issue at higher zoom level for `tiles_for_cell`.

## [0.3.2] - 2024-10-03

### Changed

- bump deps

## [0.3.1] - 2024-07-04

### Fixed

- fix rendering glitches at high zoom levels (e.g. 19+)

## [0.3.0] - 2024-05-21

### Changed

- `TileCoord` is now private.
- `parent`, ``neighbors`, `extent` and `is_eastern` for `TileID` are now private.
- `TileID::new` is now faillible.
- zoom level is now exposed as `u8` rather than `u32`.

## [0.2.2] - 2024-05-20

### Added

- add `xy` accessor to expose the TileID coordinate.

### Changed

- bump geozero

## [0.2.1] - 2024-05-17

### Added

- add tiles_for_cell` to compute the tiles that contain or intersect a cell

## [0.2.0] - 2024-05-15

### Changed

- rename `TileID::bbox` to `TileID::cells`
- add a "scratch" mode boolean parameter to `render`

## [0.1.0] - 2024-05-14

- initial release, still need some polish
