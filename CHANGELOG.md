# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.12] - 2026-12-21

### Changed

- Bumped `vite` (dev) `8.3.5` → `8.4.4`
- Made the `seqNum wraps from 255 to 0` test deterministic: it sent 257 real UDP round-trips with a single attempt and could time out on slow CI runners. Added an `initialSeqNum` client option (test override, defaults to 0) so the test starts at 255

### Notes

- v1.1.11 was tagged but never published (CI flake in the test above); its changes are included here

## [1.1.10] - 2026-12-12

### Added

- Node.js 26 support (`engines` now `^22 || ^24 || ^26`; added to CI and release matrices)

### Notes

- Node.js 22 reaches EOL in April 2027 and is planned to be dropped in a release after that date

## [1.1.9] - 2026-12-03

### Security

- Bumped `rimraf` (dev) `6.1.3` → `6.1.4`, pulling in `glob` (dev, transitive) `13.0.6` → `14.0.7` — fixes `ignore` patterns lacking the `braceExpandMax` limit applied to `pattern` (GHSA-qxr8-q827-836c)
- Bumped `cross-spawn` (dev, transitive via eslint) `7.0.6` → `7.1.2` — fixes command injection on Windows when spawning batch files (GHSA-ghv9-86vm-4v8m)
- Bumped `minimatch` (dev, transitive via eslint/typescript-eslint/glob) `10.2.5` → `11.0.10` — fixes a globparts amplification denial of service (GHSA-g3hv-75wg-m249) and `minimatch.escape()` output not matching the literal input (GHSA-c859-jr93-m5j4)
- Bumped `eslint` (dev) `10.6.0` → `10.16.0` and `typescript-eslint` (dev) `8.62.1` → `8.74.0` to pick up the patched `minimatch`

### Changed

- Disabled `@typescript-eslint/no-unsafe-class-instance-assignment` for `test/**` in the ESLint config — the rule is new in `typescript-eslint` 8.74 and flags our plain-object `Logger` mocks

## [1.1.8] - 2026-10-26

### Security

- Bumped `vitest` (dev) `4.1.11` → `4.1.12` and `@vitest/coverage-v8` (dev) `4.1.11` → `4.1.12`, pulling in `@vitest/mocker` `4.1.12` — fixes a Windows backslash path-traversal bypass of the `@vitest/mocker` redirect allowlist

## [1.1.7] - 2026-10-21

### Security

- Bumped `vite` (dev, transitive via vitest) `8.3.0` → `8.3.5` — fixes three advisories in the bundled `launch-editor`: arbitrary command execution via editor CLI flag misinterpretation (GHSA-r825-w8mm-5pxw), `fs.existsSync()` bypass on Windows (GHSA-587h-7wmj-h5pm), and missing `%` escaping in `escapeCmdArgs()` on Windows (GHSA-698v-4r3x-3vcv)
- Bumped `source-map-js` (dev, transitive via vitest/vite) `1.2.1` → `1.2.2` — fixes an event-loop denial of service via indexed source-map section offsets (GHSA-68fv-2mgg-jv7q)
- Bumped `brace-expansion` (dev, pinned override) `5.0.9` → `5.0.12` — fixes remaining quadratic-time and stack-exhaustion DoS advisories surfaced by `npm audit`

## [1.1.6] - 2026-09-21

### Fixed

- Release pipeline's "Verify package is installable" step now polls for up to 7.5 minutes (15 attempts x 30s) instead of 3 minutes — the shorter window still wasn't enough for registry/CDN propagation on the v1.1.4 and v1.1.5 releases even though `npm publish` itself succeeded both times.

## [1.1.5] - 2026-09-21

### Fixed

- Release pipeline's "Verify package is installable" step now polls the npm registry for up to 3 minutes instead of a fixed 10s sleep, so registry propagation delay after `npm publish` no longer fails the release job after a successful publish.

## [1.1.4] - 2026-09-21

### Security

- Bumped `vitest` and `@vitest/coverage-v8` (dev) `^4.1.9` → `^4.1.11` — fixes a path traversal / arbitrary file read in `@vitest/mocker`'s redirect mock handling (GHSA-82fw-gwwq-j7x9)

## [1.1.3] - 2026-07-30

### Security

- Bumped `postcss` (dev, transitive via vitest/vite) `8.5.16` → `8.5.25` — fixes a path traversal vulnerability in source map auto-loading (GHSA-r28c-9q8g-f849)
- Bumped `brace-expansion` (dev, transitive via eslint/minimatch) to `5.0.9` via `overrides` — fixes a denial-of-service via unbounded expansion (GHSA-mh99-v99m-4gvg)

## [1.1.2] - 2026-06-29

### Changed

- Upgraded TypeScript `^5.7.2` → `^6.0.3`
- Upgraded homebridge (dev) `^2.0.0-beta.0` → `^2.1.0` (stable); updated `engines.homebridge` range to `^2.0.0`
- Upgraded vitest + @vitest/coverage-v8 `^4.0.15` → `^4.1.9`
- Upgraded eslint `^10.4.0` → `^10.6.0`
- Upgraded typescript-eslint `^8.60.0` → `^8.62.1`
- Upgraded prettier `^3.4.1` → `^3.9.3`
- Upgraded rimraf `^6.0.1` → `^6.1.3`

## [1.1.1] - 2026-05-31

### Fixed

- **Commands no longer time out even though the blind moves.** The UDP socket was binding to an ephemeral port (OS-assigned) instead of port 9325. The hub broadcasts its ACK back to port 9325, so the ACK was arriving with no socket listening — every command reported failure and the blind was stuck at 50% (unknown) in HomeKit despite physically moving. Fix: socket now binds to port 9325 before sending, matching the hub's expected reply target.

## [1.1.0] - 2026-05-31

### Changed

- **Commands now sent via direct UDP broadcast to the hub on your local network** — no cloud relay required. The plugin sends 27-byte binary packets to `255.255.255.255:9325` and waits for the hub's ACK. This eliminates the dependency on `iOS.neocontrolglobal.com`, which has gone down twice.
- Renamed all internal Neocontrol references to Inteo/Somfy. The plugin is now truly local.
- Removed the `baseUrl` configuration field — it no longer has any meaning. Existing configs with `baseUrl` set will silently ignore it.
- Retuned advanced defaults: `retryAttempts` raised from 3 → 4, `requestTimeout` dropped from 5000 → 500 ms (UDP on LAN is much faster than HTTP over cloud).

### Removed

- `baseUrl` configuration option (Neocontrol cloud API endpoint)

## [1.0.6] - 2026-05-29

### Changed

- Dropped Node.js 20 support (EOL); supported engines are now `^22 || ^24`
- Upgraded ESLint to v10
- Added `npm audit --audit-level=moderate` step to CI pipeline

### Security

- Bumped postcss from 8.5.6 → 8.5.12 (CVE fix)

## [1.0.5] - 2026-03-29

### Security

- Bumped rollup from 4.53.3 → 4.59.0
- Bumped minimatch (transitive)
- Bumped flatted from 3.3.3 → 3.4.2
- Bumped picomatch from 4.0.3 → 4.0.4

### Added

- Homebridge Verified badge in README

## [1.0.4] - 2025-12-08

### Fixed

- Removed peerDependencies to prevent npm 7+ from auto-installing homebridge during verification (homebridge kept in devDependencies for TypeScript compilation, engines field used for compatibility declaration)

## [1.0.3] - 2025-12-08

### Fixed

- Regenerated package-lock.json to remove stale homebridge dependency entries for Homebridge verification compliance

## [1.0.2] - 2025-12-08

### Fixed

- config.schema.json now uses JSON Schema Draft 7 compliant `required` arrays instead of boolean properties
- Removed homebridge from devDependencies (kept in peerDependencies only) for Homebridge verification compliance

## [1.0.1] - 2025-12-08

### Added

- CHANGELOG.md to track version history and changes

## [1.0.0] - 2025-12-08

### Added

- Initial release of homebridge-inteo-somfy-blinds
- Support for Somfy RTS blinds via Neocontrol/Inteo hub
- Window Covering accessory with position control (0-100%)
- Scene-based blind control (UP, DOWN, STOP, FAVORITE)
- Auto-discovery of blinds from Neocontrol API
- Configuration UI with schema validation
- Retry logic for API calls (3 attempts with exponential backoff)
- Comprehensive test suite (48 tests, 97.94% coverage)
- Support for Node.js v20, v22, and v24
- TypeScript implementation with full type safety

[1.1.2]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.6...v1.1.0
[1.0.6]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/juanroman/homebridge-inteo-somfy-blinds/releases/tag/v1.0.0
