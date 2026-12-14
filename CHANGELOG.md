# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [26.3.0] - 2026-12-14

### Changed
- Migration to Google Ads API v26.3 (#113); proto definitions regenerated with lift measurement resources, the `lift_outcome` enum, `partner_match_user_list_view`, and reach plan/metrics updates
- Includes the v26.1 and v26.2 proto migrations, which were never published as separate crates: budget network settings, local services eligibility, and new metrics/user-interest fields
- Build dependency `walkdir` bumped from 2 to 3

### Added
- Selectable rustls crypto provider via Cargo features: `tls-ring` (default) and `tls-aws-lc`; README documents the additive-feature caveat and the C toolchain/cmake requirement (#111, #115)

## [26.0.0] - 2026-10-16

### Changed
- Migration to Google Ads API v26 (#103); proto definitions regenerated for v26
- README Protoc section clarified: build.rs shells out to `protoc` (via `PROTOC` or `PATH`) at build time and generates into `OUT_DIR`, so the published crate ships only `.proto` sources and any reasonably recent protoc builds/verifies locally; CI pins protoc 25.3 purely for reproducible generated code

## [25.1.0] - 2026-09-01

### Changed
- Migration to Google Ads API v25.1 (#86); proto definitions regenerated for v25 with lifecycle-goal types removed upstream and `campaign_goal_settings` expanded
- Weekly schedule moved to off-peak US hours (#90): detect Thursday 04:30 UTC, issue-worker 05:00 UTC
- Upgrade workflow now derives PR and commit subjects from the upgrade issue title
- `GoogleAdsRow::get()` and descriptor handling refactored for testability; coverage of `lib.rs` raised from 85% to ~96% (#88)

### Added
- `CICD.md` documenting the automated upgrade pipeline and CI/CD design

## [24.2.0] - 2026-08-29

### Changed
- Migration to Google Ads API v24; crate version now mirrors the API version (24.2.0 → API v24.2)
- Descriptor FQN prefixes and build.rs outputs derive from the crate version at compile time; no version literals in library source besides the version alias

### Added
- `DynamicMutationBuilder` for constructing mutation requests dynamically via descriptor reflection (#54)
- `current_gads_version` alias at the crate root as the single hand-edit anchor for API upgrades
- Automated upgrade pipeline: release detection → upgrade issue → deterministic migration → validation → AI repair (max 5 attempts) → PR (#64–#74); adds resume mode, transient-failure resilience, and stuck-issue reclamation

## [23.2.0] - 2026-04-11

### Changed
- Migration to Google Ads API v23.2
- Versioning scheme switched from `0.x.y` to major.minor mirroring the Google Ads API version (0.23.2 → 23.2.0)
- `GoogleAdsRow::get()` rewritten from hardcoded match-arm macros to prost-reflect dynamic field access (#52), supporting any field without per-field match arms

### Added
- Consumer surface validation tests
- `customer_user_access` resource support in `get()`
- Cross-platform `update.sh` (macOS and Linux)

## [0.13.0] - 2025-02-03

### Changed
- Migration to Google Ads API v23
- Renamed campaign date fields: `start_date_time` and `end_date_time`

### Removed
- Asset performance metric fields removed in v23 API

## [0.12.1] - 2025-10-26

### Added
- Support for campaign.asset_automation_settings field
- Support for asset_group.final_urls field
- Support for asset_group.final_mobile_urls field
- Support for campaign.start_date field
- Add CHANGELOG file based on git tags

## [0.12.0] - 2025-10-18

### Changed
- Migration to Google Ads API v22

## [0.11.2] - 2025-10-17

### Changed
- Update tonic requirement from 0.8.0 to 0.14.2 (#42)

### Added
- Add CodeCov badge

## [0.11.1] - 2025-10-17

### Changed
- Remove path for descriptor since it's unused and breaks downstream build
- Move to futures 0.3.31 to resolve warning
- Update build-print requirement from 0.1 to 1.0
- Update prost-build requirement from 0.11 to 0.14
- Update tower requirement from 0.4 to 0.5

### Added
- Add integration tests for gRPC client and protobuf generation

### Fixed
- Code formatting improvements (cargo fmt)

## [0.11.0] - 2025-10-13

### Changed
- Migrate to Google Ads API V21 (#39)

### Added
- Implement get() match arms for all metrics and most attributes in v19 (#37)

### Fixed
- Fix missing gRPC client generation by switching back to tonic_build

## [0.10.0] - 2025-03-01

### Changed
- Upgrade to Google Ads API V19
- Update README

## [0.9.2] - 2025-02-09

### Fixed
- Fix build issues on Windows (#33)

## [0.9.1] - 2025-02-07

### Added
- Support additional ad_group_ad and change_event columns (#32)

## [0.9.0] - 2024-11-21

### Changed
- Migrate to Google Ads API v18 (#29)

## [0.8.0] - 2024-08-10

### Changed
- Upgrade to Google Ads API v17.1 (#27)
- Update README with correct Google Ads version

## [0.7.0] - 2024-04-14

### Changed
- Migrate to Google Ads API v16
- Fix proto errors

## [0.6.0] - 2023-11-25

### Changed
- Migrate to Google Ads API v15

### Added
- Add Google Ads API version information

## [0.5.1] - 2023-09-12

### Added
- Support Google Labels (#17)
- Add credits to README

### Fixed
- Fix GitHub action badge

### Changed
- Remove old obsolete GitHub workflows
- Update README

## [0.5.0] - 2023-08-13

### Added
- Initial tagged release with Google Ads API support

[26.3.0]: https://github.com/mhuang74/googleads-rs/compare/v26.0.0...v26.3.0
[26.0.0]: https://github.com/mhuang74/googleads-rs/compare/v25.1.0...v26.0.0
[25.1.0]: https://github.com/mhuang74/googleads-rs/compare/v24.2.0...v25.1.0
[24.2.0]: https://github.com/mhuang74/googleads-rs/compare/v23.2.0...v24.2.0
[23.2.0]: https://github.com/mhuang74/googleads-rs/compare/v0.13.0...v23.2.0
[0.13.0]: https://github.com/mhuang74/googleads-rs/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/mhuang74/googleads-rs/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/mhuang74/googleads-rs/compare/v0.11.2...v0.12.0
[0.11.2]: https://github.com/mhuang74/googleads-rs/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/mhuang74/googleads-rs/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/mhuang74/googleads-rs/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/mhuang74/googleads-rs/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/mhuang74/googleads-rs/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/mhuang74/googleads-rs/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/mhuang74/googleads-rs/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/mhuang74/googleads-rs/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/mhuang74/googleads-rs/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/mhuang74/googleads-rs/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/mhuang74/googleads-rs/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/mhuang74/googleads-rs/releases/tag/v0.5.0
