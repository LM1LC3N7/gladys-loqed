# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for LOQED (no logo: none found on the official site)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- LOQED Touch smart lock through the local API of its bridge: lock state
  (locked, unlocked, open, moving, jammed), position, battery, last command.
- Lock button, always allowed and never held back; kept until a read shows
  the lock locked, sent again (3 accepted sends at most).
- Unlock and Open buttons, off by default (`allow_unlock`, `allow_open`),
  decided on a fresh read, guarded in `/data` before they leave.
- Webhooks of the bridge through the `loqed-webhook` receiver: signature,
  time, replay, sender and bridge checked; registered by the integration.
- "Test the connection" and "Use the bridge now answering" actions.

[Unreleased]: https://github.com/LM1LC3N7/gladys-loqed/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-loqed/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-loqed/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-loqed/releases/tag/v0.1.1
