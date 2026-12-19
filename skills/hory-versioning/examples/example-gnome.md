# Changelog

We follow Hory versioning (**Simple `MAJOR.MINOR`**) and [Keep a Changelog](https://keepachangelog.com/). yourapp is a single GNOME surface.

<details>
<summary>To see more about versioning, expand this.</summary>

By default, version strings use **`MAJOR.MINOR`** with **no `v` prefix** (e.g. `1.0`, `0.2-beta`). A leading `v` is optional if the project prefers it.

- **`0.x`**: not yet fully stable or complete, though minimally usable.
- **`1.0`**: stable and ready for daily use.
- **Silent patches / hotfixes**: bump the third digit only in manifests/builds (`1.0.1` → `1.0.4`) without a changelog entry or announcement; publicly it stays `1.0` until the next announced `MAJOR.MINOR` release rolls everything up.

Here the installable surface is **GNOME** (GTK4 + libadwaita). Other apps swap in their own names the same way — e.g. **CLI**, **Desktop**, **Web** — whatever you actually ship.

| Part | What you install | Example |
| --- | --- | --- |
| **GNOME** | `yourapp` desktop terminal | `1.0` |

With one surface there is no `m` in the tag and no per-surface sections — just the version notes.

Each release heading is the version and date (`## 1.0 · 01/08/2026`); under it, a short summary ends with a plain sentence like: “This version was made for GNOME as a stable release on 01/08/2026 (1.0).”

### What the pre-release suffix means

| Suffix | In plain words |
| --- | --- |
| **-alpha** | Very early. Expect missing pieces and lots of bugs. |
| **-beta** | Mostly there, but still rough. Fine to try; not the “official” install. |
| **(no suffix)** | Stable — ready for daily use. This is what we put on GitHub Releases and the AUR. |

Stable releases carry no channel suffix. While a large rewrite is settling, builds stay **beta**.

</details>

## 1.0 · 01/08/2026

First stable release: session restore depth, launch flags, bottom tabs, command presets, and fixes rolled up from 0.2. This version was made for GNOME as a stable release on 01/08/2026 (1.0).

- Split-tree session restore keeps nested pane orientation and divider ratios in `session.toml` (old flat `panes` lists still open as a horizontal chain).
- Window geometry — width, height and maximized — round-trips with the session.
- CLI launch surface on the same app: `--working-directory` / `-d`, `-e` / `--command` / `--`, and a directory positional; a second instance opens a tab in the primary window.
- Tab bar can sit under the content (`tabs = "bottom"`); Preferences and `window.tabs` accept it.
- `scroll.lines` sets VTE scrollback length (default 10 000).
- Named `[[command]]` presets (`name` + `argv`, optional `cwd`) show up in the command palette as “Run: …”.
- Chrome follows `gtk-decoration-layout` and the chrome font from `gtk-font-name` / DPI.
- Various other small tweaks

## 0.2-beta · 31/07/2026

Engine rewrite onto system VTE and a cleaner first-run config. This version was made for GNOME with a beta release channel on 31/07/2026 (0.2-beta).

- Terminal surface embeds stock VTE via `vte4` instead of `libghostty-vt` and a custom Cairo paint path — no Zig at build time.
- First run writes built-in defaults only; Ghostty config import is gone. Existing yourapp `config.toml` keys are kept.
- Search uses VTE regex find next/previous (match-count UI removed).
- Session restore is layout + cwd only; scrollback dumps from ≤0.1.x are cleared on save/restore.
- `TERM=xterm-256color` (was `xterm-ghostty`).
- Various other removals and cleanups (Kitty graphics path, custom PTY paint profiler, and related crates)

## 0.1 · 31/07/2026

Program identity for nested CLIs, clipboard OSC 52, and optional scrollback persistence. This version was made for GNOME as a stable release on 31/07/2026 (0.1).

- `TERM_PROGRAM` / `TERM_PROGRAM_VERSION` on every PTY so tools can recognise yourapp; `XTVERSION` includes the package version.
- OSC 52 clipboard writes land in the GTK clipboard (or primary selection).
- Optional `window.session_restore_scrollback` stores pane VT dumps under `~/.hory/yourapp/scrollback/` (off by default — history can hold secrets).
- Various other small tweaks
