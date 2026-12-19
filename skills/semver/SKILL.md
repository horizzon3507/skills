---
name: semver
description: Apply pure Semantic Versioning 2.0.0 (MAJOR.MINOR.PATCH, pre-release identifiers, build metadata, precedence rules) with no custom channels or surface conventions. Only use when explicitly requested or for libraries/SDKs; for Hory apps use hory-versioning.
license: Apache-2.0
---

# Semantic Versioning 2.0.0

Follow pure [Semantic Versioning 2.0.0](https://semver.org/). Do not add custom surface markers, channel rules, or changelog templates beyond what the project already uses.

## Format

`MAJOR.MINOR.PATCH[-prerelease][+build]`

- **MAJOR**: incompatible API changes.
- **MINOR**: new functionality added in a backward-compatible manner.
- **PATCH**: backward-compatible bug fixes.
- **Pre-release** (optional): hyphen followed by dot-separated identifiers (`1.0.0-alpha`, `1.0.0-alpha.1`, `1.0.0-0.3.7`, `1.0.0-rc.1`). Has lower precedence than the associated normal version.
- **Build metadata** (optional): plus followed by dot-separated identifiers (`1.0.0+20130313144700`). Ignored when determining version precedence.

## Core rules

1. Declare a public API.
2. Numeric identifiers (`MAJOR`, `MINOR`, `PATCH`) must be non-negative integers without leading zeroes.
3. Once a versioned package is released, its contents must never be modified. Any change requires a new version.
4. Major version zero (`0.y.z`) is for initial development; anything may change at any time and the public API should not be considered stable.
5. `1.0.0` defines the public API.
6. Incrementing `MINOR` resets `PATCH` to `0`. Incrementing `MAJOR` resets both `MINOR` and `PATCH` to `0`.
7. Standard SemVer does not require a `v` prefix (git tags may use `v1.0.0` if the repository already does).
8. Deprecate functionality in a `MINOR` release before removing it in a `MAJOR` release.

## Precedence

Compare `MAJOR`, `MINOR`, and `PATCH` numerically in order. When equal, compare pre-release identifiers left to right: numeric identifiers numerically, alphanumeric identifiers lexically in ASCII order, numeric lower than non-numeric. A larger set of pre-release fields has higher precedence when preceding identifiers are equal. Build metadata is ignored.
