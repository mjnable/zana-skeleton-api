# Changelog

All Zana packages share one version number and are released together. A release that did
not change this project is not listed.

## 2.42.0 — unreleased

### Added

- `AGENTS.md` has a User interface section (FE-88) linking the Zana UI/UX standard of the installed version, for
  whoever builds a frontend on this API; `tests/AgentsFileTest.php` checks it.

## 2.22.0 — 2026-11-14

### Added

- `AGENTS.md` for Zana 2.22: `tests/SecurityTest.php` attacks every route.
- Requires the Zana packages at ^2.22.
- `tests/SecurityTest.php` attacks every route in memory with `assertRoutesWithstandAttacks()` (mj-zana/testing 2.22,
  FE-68): a new route is attacked as soon as it exists, and CI fails when one does not withstand it. It signs in a
  user without roles with a token from `POST /api/tokens`, so the routes that need a user are attacked as well.

## 2.21.0 — 2026-11-14

### Changed

- `AGENTS.md` for Zana 2.21: every route says who may reach it.
- Requires the Zana packages at ^2.21.
- `security.strict` is on (FE-68): the security rules of `check` are errors, so a route that does not say who may
  reach it fails `check`, CI and `release:build`. The pages, and the token endpoint of the API, say why they are
  public with `#[PublicRoute]`.
- CI runs `composer audit`, and fails on a known vulnerability in a dependency.

## 2.20.0 — 2026-11-14

### Changed

- `AGENTS.md` for Zana 2.20: users' URLs through `safe_url()`, forms through `only()`, and request input
  in queries through the allow-list methods.
- Requires the Zana packages at ^2.20.
- `composer serve` keeps running past Composer's 300-second limit, and listens on `127.0.0.1:8000`, which answers on IPv4
  everywhere and leaves 8080 to the website skeleton, so the two run side by side (FE-71). `app.url` follows.
- The container cache line says that it is used in production only (FE-70).
- CI runs `check` on a migrated SQLite file in the runner's temporary folder, not on the tests' database in memory,
  which every command starts empty: the run warned "Migration … has not run" each time (FE-69). Without the
  migrate step, `check` still reports the missing tables.

## 2.19.2 — 2026-11-07

### Security

- `AGENTS.md` for Zana 2.19.2: templates do not escape objects, a URL from users needs its scheme checked, and
  uploads go through `UploadedFileStore`.

## 2.19.1 — 2026-11-07

### Security

- `IssueTokenHandler` checks a password for an unknown e-mail address too, so the time taken no longer shows which
  accounts exist. Projects created from an earlier version have their own copy of this handler: make the same change
  in `modules/Accounts/Application/Features/IssueToken/IssueTokenHandler.php`.

## 2.19.0 — 2026-11-07

### Changed

- `AGENTS.md` for Zana 2.19.
- Requires the Zana packages at ^2.19.

## 2.18.0 — 2026-11-07

### Changed

- `AGENTS.md` for Zana 2.18.
- Requires the Zana packages at ^2.18.

## 2.17.0 — 2026-11-06

### Changed

- `AGENTS.md` for Zana 2.17.
- Requires the Zana packages at ^2.17.

## 2.16.0 — 2026-11-06

### Changed

- `AGENTS.md` for Zana 2.16.
- Requires the Zana packages at ^2.16.

## 2.15.0 — 2026-11-06

### Changed

- `AGENTS.md` for Zana 2.15.
- Requires the Zana packages at ^2.15.

## 2.14.0 — 2026-11-05

### Changed

- `AGENTS.md` for Zana 2.14.
- Requires the Zana packages at ^2.14.

## 2.13.0 — 2026-11-05

### Changed

- `AGENTS.md` for Zana 2.13.
- Requires the Zana packages at ^2.13.

## 2.12.0 — 2026-11-04

### Changed

- The `Accounts` module runs on the DBAL connection of mj-zana/database 2.12, unchanged.
- `AGENTS.md` for Zana 2.12.
- Requires the Zana packages at ^2.12.

## 2.11.0 — 2026-11-01

### Changed

- `AGENTS.md` for Zana 2.11, which names `make:plan`.
- Requires the Zana packages at ^2.11.

## 2.10.0 — 2026-11-01

### Changed

- `config/mediator.php` enables `ValidationBehavior`; `user:create` relies on it and shows invalid
  input field by field (FE-53).
- `AGENTS.md` for Zana 2.10.
- Requires the Zana packages at ^2.10.

## 2.9.0 — 2026-11-01

### Added

- The API skeleton (ADR-024, FE-50): logging, HTTP, routing, cache, security, mediator,
  serialization, validation, database and console, and the maker in development.
- An `Accounts` module: users in the database, `POST /api/tokens` (rate-limited), `GET /api/me`,
  and `user:create`.
- Errors in problem JSON for every client (`http.json_errors`), and `public/503.json` when the
  application cannot start.
- Tests that run without `.env` (`config/testing/`), `AGENTS.md`, and a CI workflow that runs the
  tests and `check`.
