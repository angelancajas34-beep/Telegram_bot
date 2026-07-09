# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows its own `MAJOR.MINOR.PATCH` versioning tied to
architecture stability rather than strict SemVer.

---

## [2.3.2] - 2026-07-09

### Changed
- **Prerequisites** updated from `Deno 1.x` to `Deno 2.x` as the minimum supported runtime.
- `deno.yml` GitHub Actions workflow updated: Deno 2.x target, SHA-pinned actions, dependency caching, and `deno fmt` step added.
- `docs` last-updated date bumped from `2026-07-03` to `2026-07-09`.

### Added
- **Local CI Check** section in README documenting `ci.sh` as a local mirror of the GitHub Actions pipeline (`deno fmt --check`, `deno lint`, `deno test -A`).
- `ci.sh` — new local CI runner script.
- `src/connectors/deno-connector.ts` added to documented project structure.
- Contribution guideline: run `./ci.sh` locally before opening a PR.

### Fixed
- `src/connectors/deno-connector.ts` — corrected `EventEmitter` import.

---

## [2.3.1] - 2026-07-03

### Notes
- Baseline snapshot prior to the Deno 2.x / CI tooling updates above.
- Three-layer architecture (Engines → Runtime Services → External Tools) and the 13-step runtime pipeline established as the core design.
- Atomic KV commit rule formalized: every runtime execution commits exactly five categories (`state`, `audit`, `aggregates`, `outbox`, `queue`) in one `kv.atomic()` transaction.

---

## Versioning Notes

- **PATCH** releases: tooling, CI, docs, dependency/runtime version bumps.
- **MINOR** releases: new engines, new FSM states, new delivery targets.
- **MAJOR** releases: changes to the three-layer architecture or the atomic commit contract.

## Unreleased

- Track upcoming changes here before cutting a new version.
