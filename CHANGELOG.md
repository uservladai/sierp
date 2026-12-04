# Changelog

All notable changes to the Sierp / Sierp-T project are documented in this
file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows SemVer: while the project is in 0.x, breaking changes are
allowed; version 1.0 is a promise of stability, and it will be made no earlier
than the promise can be kept.

## [Unreleased]

## [0.001] — 2026-12-04

### Added

- The specification of the Sierp (binary) and Sierp-T (ternary) languages,
  Parts I–III: syntax, semantics, memory.
- Part IV: the neural-network subsystem (`std::nn`), including the autodiff
  semantics and the "graph"/"grad" terminology.
- The standard library: module contracts (`docs/stdlib.md`).
- The diagnostic codes registry: kinds, ranges, the full list of codes.
- The diagnostics wrapper: the @-format (subsystem@number@category@mnemonic),
  categories, application rules.
- The methodology of specification elaboration levels
  (`docs/meta/spec-levels.md`).
- Documentation: README (en), the introductory tour, CONTRIBUTING, the Code
  of Conduct.
- Licenses: MIT (code), CC-BY-4.0 (documentation).

[Unreleased]: https://github.com/<owner>/sierp/compare/0.1...HEAD
[0.1]: https://github.com/<owner>/sierp/compare/0.0...0.1
