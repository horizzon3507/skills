# Changelog

We follow Hory versioning (**Simple `MAJOR.MINOR`**) and [Keep a Changelog](https://keepachangelog.com/). yourapp is a single CLI surface.

<details>
<summary>To see more about versioning, expand this.</summary>

By default, version strings use **`MAJOR.MINOR`** with **no `v` prefix** (e.g. `1.0`, `0.2-beta`). A leading `v` is optional if the project prefers it.

- **`0.x`**: not yet fully stable or complete, though minimally usable.
- **`1.0`**: stable and ready for daily use.
- **Silent patches / hotfixes**: bump the third digit only in manifests/builds (`1.0.1` → `1.0.4`) without a changelog entry or announcement; publicly it stays `1.0` until the next announced `MAJOR.MINOR` release rolls everything up.

Here the installable surface is **CLI** (`yourapp` / `yapp`). Other apps swap in their own names the same way — e.g. **GNOME**, **Desktop**, **Web** — whatever you actually ship.

| Part | What you install | Example |
| --- | --- | --- |
| **CLI** | `yourapp` / `yapp` in the terminal | `0.2` |

With one surface there is no `m` in the tag and no per-surface sections — just the version notes.

Each release heading is the version and date (`## 0.2 · 18/07/2026`); under it, a short summary ends with a plain sentence like: “This version was made for CLI as a stable release on 18/07/2026 (0.2).”

### What the pre-release suffix means

| Suffix | In plain words |
| --- | --- |
| **-alpha** | Very early. Expect missing pieces and lots of bugs. |
| **-beta** | Mostly there, but still rough. Fine to try; not the “official” install. |
| **(no suffix)** | Stable — ready for daily use. This is what we put on GitHub Releases and the AUR. |

Stable releases carry no channel suffix.

</details>

## 0.2 · 18/07/2026

Filtering, home shortcuts, richer previews, `tree`, and AUR packaging. This version was made for CLI as a stable release on 18/07/2026 (0.2).

- Case-insensitive name filter with `/`; an empty filter restores the full directory.
- Jump home with `~` and toggle the previous location with `-`.
- Bounded text and source-code previews for common readable formats; the preview panel picks Kitty graphics, source text or file metadata as needed.
- `tree` / `t` command with configurable recursion depth.
- AUR package `yourapp` (optional ImageMagick) and a GitHub Release workflow that can refresh the AUR package.
- Various other small tweaks

## 0.1 · 18/07/2026

First public cut of the terminal file manager. This version was made for CLI as a stable release on 18/07/2026 (0.1).

- Dual binaries `yourapp` and short alias `yapp`, with an interactive alternate-screen UI.
- Keyboard navigation (arrows, Vim keys, paging, first/last), plus mouse row select and wheel scroll.
- Browse, open with the system app, hidden-file toggle, and sort by name, size or mtime.
- Internal clipboard with copy / cut / paste and collision-safe copy names; create, rename and confirmed delete.
- Plain `list` and `info` commands, with automatic plain-output fallback outside a TTY.
- Kitty Graphics Protocol image previews (optional ImageMagick for JPEG, GIF, WebP, BMP, TIFF) with Kitty / Ghostty / WezTerm detection.
- Various other UI polish and tests
