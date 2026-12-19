---
name: hory-versioning
description: Apply Hory-style changelog and versioning rules (Simple MAJOR.MINOR default without v, optional v prefix, patch digit only for hotfixes/small patches, alpha/beta pre-release channels, no suffix for stable, mixed m releases, surface sections, human summary lines). Use when creating or updating CHANGELOG.md / VERSIONING.md, cutting a release, or the user mentions Hory-style versioning, channels, or mixed releases.
license: Apache-2.0
---

# Hory versioning

Write and migrate changelogs in the **Hory** style. Match the closest example below; adapt surface names to the project (CLI, Desktop, GNOME, Web, GTK, …).

## Examples (read before writing)

| File | Shape | Use when |
|------|--------|----------|
| [examples/example-multi-surface.md](examples/example-multi-surface.md) | Multi-surface (CLI + Desktop) with `m` | App ships more than one installable surface |
| [examples/example-gnome.md](examples/example-gnome.md) | Single surface **GNOME** | GTK / desktop-only app |
| [examples/example-cli.md](examples/example-cli.md) | Single surface **CLI** | Terminal-only app |

**Always open the matching example** and mirror its structure (intro, `<details>` versioning blurb, headings, summary line, bullets). Do not invent a parallel layout.

## Workflow

1. **Detect surfaces** from the repo (binaries, desktop app, web, GTK, …). Pick multi-surface / GNOME / CLI example accordingly.
2. **Locate changelog** — prefer `CHANGELOG.md` at repo root. If missing, create one from the chosen example (replace product-specific names/paths with this project’s).
3. **If a changelog already exists** — keep historical facts; rewrite headings and entry shape to Hory style. Preserve dates; convert to `DD/MM/YYYY` in headings. Add or refresh the top intro + `<details>` block to match the example (project surfaces — write them fresh, never copy-paste from another project).
4. **New release entry** — prepend under the details block:
 - Heading: `## [v]X.Y[m][-channel] · DD/MM/YYYY` (default has no `v`, e.g. `1.2`, `0.2-beta`, `1.0`).
 - One short summary sentence ending in human prose naming surface(s), channel (if pre-release; or stable release when unsuffixed), date, and version again.
 - Mixed (`m`): `###` sections per surface, **heavier work first**.
 - Single surface: bullets only (no `###` surface split).
 - Detailed feature bullets; collapse noise as `Various other small tweaks` / `Various other bug fixes` / `Various other UI polish` (at most one catch-all per surface section or entry).
 - Roll up any silent hotfixes / small patches shipped since the previous announced `MAJOR.MINOR` release into this new entry (do not delete or overwrite the previous release entry).
5. **Align versions** — manifests like `Cargo.toml` and `package.json` require 3 numbers, so use `X.Y.0` for announced releases (and `X.Y.0-alpha` / `X.Y.0-beta` for pre-releases). Bump the final digit silently (`X.Y.1`, `X.Y.2`, …) only for internal hotfixes / small patches without adding a changelog entry or announcement; publicly it remains `X.Y` until the next `MAJOR.MINOR` release rolls them up. Keep the project’s `v` convention consistent (no `v` by default; `v` only if the project already uses it or the user asks for it).
6. **Do not** paste an agent rule checklist into the changelog. The public doc stays user-facing like the examples.

## Tag shape (agent checklist)

- **Default format**: `X.Y` (Simple `MAJOR.MINOR`, **no `v` prefix** by default).
  - **`0.x`**: the app is not yet fully stable or complete, though minimally usable.
  - **`1.0`**: signals the app is stable and ready for daily use.
  - **`MAJOR`**: big change, rewrite, or major breaking shift (or reaching `1.0`).
  - **`MINOR`**: announced release of features, improvements, and rolled-up hotfixes/small patches.
- **Silent patches / hotfixes**: bump only the 3rd digit in manifests/builds (`1.2.1` → `1.2.4`) without announcing or creating changelog entries. Publicly the version stays `1.2` (optional: expose `1.2.4` or commit hash inside “About” / `--version` for debugging). When the next release is announced (`1.3`, manifest `1.3.0`), roll all accumulated patches into its changelog entry above `1.2`.
- **Optional `v` prefix**: omit by default; use `v` only when the project already started with `v` or explicitly requests it.
- **Pre-release channel**: `-alpha` | `-beta` only. **Stable releases have no channel suffix** (do not use `-stable`).
- **Mixed**: insert `m` before the pre-release channel (`0.2m-beta`), or at the end for a stable mixed release (`0.2m`, `1.0m`), only when more than one surface truly changed; split notes per surface so weight is obvious.
- Prefer a single-surface cut when the other surface only “came along” with no real user-facing change.

## Libraries / SDKs

Use the `semver` skill (pure SemVer 2.0.0) on the package registry (e.g. crates.io). No surfaces, no `m`, no custom channels.
