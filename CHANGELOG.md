# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.0] - 2026-12-21

### Added

- Documentation structure adopted from `project-starter-template-en`:
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`,
  `.editorconfig`, `.gitignore`, issue/PR templates, and a `docs/` folder.

### Changed

- **Breaking changes explained** (`feat!:` and `BREAKING CHANGE:`), in the README and
  in `.gitmessage`, which also gains the optional scope.

### Removed

- **The `wip` and `hack` types.** They are not Conventional Commits types and leave
  half-finished commits in the history.

### Fixed

- **The README cloned `template-gitmessage`**, the repository's old name.
- **The subject is lowercase.** The tip to capitalize it contradicted its own examples
  (`feat: add…`).

## [1.0.0] - 2026-07-01

### Added

- `.gitmessage` file with the Git commit message template in English.
- `README.md` with the full guide: tips, types, structure, and examples.
- `LICENSE` (MIT).
- Community files: code of conduct, contributing guide, and `FUNDING.yml`.

<!--
Version comparison links:
[Unreleased]: https://github.com/brayandiazc/gitmessage-template-en/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/brayandiazc/gitmessage-template-en/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/brayandiazc/gitmessage-template-en/releases/tag/v1.0.0
-->
