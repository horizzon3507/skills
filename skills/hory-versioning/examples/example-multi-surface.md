# Changelog

We follow Hory versioning (**Simple `MAJOR.MINOR`**) and [Keep a Changelog](https://keepachangelog.com/). CLI and Desktop version separately.

<details>
<summary>To see more about versioning, expand this.</summary>

By default, version strings use **`MAJOR.MINOR`** with **no `v` prefix** (e.g. `1.2`, `0.2-beta`). A leading `v` is optional if the project prefers it.

- **`0.x`**: not yet fully stable or complete, though minimally usable.
- **`1.0`**: stable and ready for daily use.
- **Silent patches / hotfixes**: bump the third digit only in manifests/builds (`1.2.1` → `1.2.4`) without a changelog entry or announcement; publicly it stays `1.2` until the next announced `MAJOR.MINOR` release rolls everything up.

Here the installable surfaces are **CLI** and **Desktop**. Other apps swap in their own names the same way — e.g. **GTK**, **Web**, **GNOME** — whatever you actually ship.

| Part | What you install | Example |
| --- | --- | --- |
| **CLI** | `yourapp` / `yapp` in the terminal | `0.2` |
| **Desktop** | the visual app | `0.1-beta` |

A new CLI does not always mean a new Desktop app, and the other way around.

Sometimes one cut ships **both** surfaces. That is a **mixed release**: one tag with an `m` before the pre-release channel (ex: `0.2m-beta`), or at the end for a stable release (ex: `0.2m`, `1.0m`), and the notes break out each surface so a small touch on one side does not look equal to a large cut on the other.

Each release heading is the version and date (`## 0.3m-beta · 30/07/2026`); under it, a short summary ends with a plain sentence like: “This version was made for both desktop and CLI with a beta release channel on 30/07/2026 (0.3m-beta).”

### What the pre-release suffix means

| Suffix | In plain words |
| --- | --- |
| **-alpha** | Very early. Expect missing pieces and lots of bugs. |
| **-beta** | Mostly there, but still rough. Fine to try; not the “official” install. |
| **(no suffix)** | Stable — ready for daily use. This is what we put on GitHub Releases and the AUR. |

Stable releases carry no channel suffix. While the desktop app is still settling, builds stay **beta**.

</details>

## 0.3m-beta · 30/07/2026

Desktop bundle id rename, matching CLI identity touch, plus silent fixes accumulated since 0.2. This version was made for both desktop and CLI with a beta release channel on 30/07/2026 (0.3m-beta).

### Desktop

- Bundle identifier is now `io.hory.yourapp` (was `com.example.oldapp`). Reinstall the `.desktop` file if an old install still shows up under the previous id.
- Rolled-up hotfixes and small patches from `0.2` internal builds (`0.2.1`–`0.2.3`).
- Various other small tweaks

### CLI

- Help / about text now mention the same `io.hory.yourapp` family id where relevant.
- Various other small tweaks

## 0.2m-beta · 29/07/2026

Shared config path move under `~/.hory/yourapp/`. This version was made for both desktop and CLI with a beta release channel on 29/07/2026 (0.2m-beta).

### Desktop

- Settings UI and on-disk state read/write the new `~/.hory/yourapp/` layout (config, cache, playlists).
- First launch migrates leftover data from the previous unversioned `~/yourapp/` path when present.
- Various other small tweaks

### CLI

- `yourapp` / `yapp` resolve config and cache from `~/.hory/yourapp/` the same way as Desktop.
- Various other small tweaks

## 0.1-beta · 21/07/2026

Big Desktop beta: playlists, shelves, focus, download, playback tools, lyrics and tags. This version was made for desktop with a beta release channel on 21/07/2026 (0.1-beta).

- Local playlists: create, rename, delete, add/remove tracks; import and export M3U. Same engine as `msc playlist …` on the CLI.
- Smart shelves for recent listening gaps: Played this week, No cover, Incomplete albums.
- Listening focus mode hides the chrome so you only get cover + scrub (Esc to leave).
- Desktop yt-dlp download dialog (search → select → download into the music folder).
- Pitch & speed, ReplayGain (`off` / `track` / `album`), offline lyrics, and light tag edit from the UI.
- Various other UI polish
