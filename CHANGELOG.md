# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Versions
are upstream StackRox's: each release ships that StackRox version.

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [5.0.0] - 2026-11-12

### Added
- StackRox Scanner V4 5.0.0 (indexer + matcher) built from the upstream release
  without the `release` tag, so it fetches the public `v4` vulnerability bundle
  directly and runs with no Central.
- `stackrox-certs`: mints a private CA, the `SCANNER_V4_SERVICE` server identity
  and the `CENTRAL_SERVICE` client identity Scanner V4 authorizes. Idempotent.
- `stackrox-entrypoint`: renders the scanner config from the environment
  (Postgres host, port, user, database) and starts the scanner. The password
  comes only from `SCANNER_DB_PASSWORD_FILE`, a mounted podman secret;
  `SCANNER_DB_PASSWORD` is refused.
- `stackrox-scan IMAGE`: scans one image against the running scanner and prints
  the JSON report.
- Boot gate (scanner + Hummingbird `postgresql:18` in a pod with no network but
  its loopback, the password a podman secret, readiness 200) and a contract test
  (version, bundle stream, cert identities). `tests/entrypoint.sh`, run before
  the boot gate, holds each password refusal (in the environment, unset,
  missing, empty, unreadable) to a nonzero exit and an empty `$STACKROX_HOME`.
- The build resolves no Go modules: `deps/go.mod` and `go.sum` are upstream
  5.0.0's with grype's flagged modules at their fixed releases, built with
  `-mod=readonly`, and the release tarball is checked against its sha256.
