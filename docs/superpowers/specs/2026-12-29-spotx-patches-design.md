# SpotX-style patches for the Spotifast fork

## Intent

Bring the behaviors of [SpotX-Bash](https://github.com/SpotX-Official/SpotX-Bash)
that can exist in a native Spotifast fork into `MdRezaV/spotifast`.

SpotX-Bash patches the official Spotify desktop client's Electron/JS assets.
Spotifast is a Rust/egui app with no official client underneath, so the work is
a native port of what applies, not a patch script.

## Mapping

| SpotX-Bash behavior | Fork decision |
| --- | --- |
| Block audio, banner and video ads | Nothing to implement: Spotifast has no ad code, ad UI or ad endpoints, and playback requires Premium. |
| Hide audiobooks, episodes and podcasts on home screen | Implement: `hide_podcasts` setting (default on) hides the Home "Your podcasts" shelf and skips loading Home episodes for it. |
| Block logging | Implement: `write_logs` setting (default off). Off means no log file, no panic log, and no logger output unless `--verbose` is passed. Spotifast logs only locally; nothing is uploaded. |
| Block automatic updates | Implement: update flags default off, `Settings::load` forces `check_for_updates` and `update_automatically` off, and the updater source points at `MdRezaV/spotifast` instead of upstream so self-updates cannot replace the fork with unpatched upstream. |
| Enable developer mode / experimental features | Not implemented: those are Spotify client feature flags with no Spotifast equivalent. |
| Free-tier patches (ad-free playback on free accounts, hide upgrade button) | Not implemented: Spotifast's librespot/Soloist playback cannot play free accounts because Spotify refuses audio keys server-side; making it work would be a subscription/DRM bypass, against the project's rules. There is no upgrade button to hide. |
| Installer helper features | Not applicable. |

## Goals

- The three applicable patches work out of the box in this fork.
- The two new toggles are visible and searchable in Settings under a
  "SpotX patches" section.
- Existing tests keep passing; new tests cover the settings defaults, the
  hidden shelf, the skip-load path, and the fork update source.

## Non-goals / anti-goals

- No fake "developer mode" or "experimental features" UI.
- No ad-blocking code paths for ads that do not exist.
- No free-tier playback, token spoofing, DRM bypass, or alternative audio
  sources.
- No edits to `assets/i18n/*.po` or `spotifast.pot`: new interface strings use
  `gettext` and fall back to English where untranslated.

## Decisions

- `Settings` gains `pub hide_podcasts: bool` (default `true`) and
  `pub write_logs: bool` (default `false`). The container already uses
  `#[serde(default)]`, so older settings files receive the defaults.
- `Settings::load` overrides `check_for_updates = false` and
  `update_automatically = false` after parsing, so a previously saved `true`
  cannot re-enable updates. The in-app switches stay, but a change only lasts
  until the next start.
- `updates.rs` `CONFIG` and `DOWNLOADS` point at `MdRezaV/spotifast`.
- `entrypoint.rs` loads settings before logger setup and builds
  `fastframe_log::Logging` with `.file(...)`, `.panic_log(...)` only when
  `write_logs` is true. The filter is `off` when both `write_logs` and
  `--verbose` are false.
- Settings UI adds a "SpotX patches" section before "Updates" with switches
  for both new fields.

## Constraints

- Rust 1.98.0 pinned by `rust-toolchain.toml`.
- Follow existing `settings.rs` / `ui/settings.rs` patterns (section,
  `RowText`, `filtered_row`, `widgets::switch`, `changed = true`).
- Linux build dependencies are already present on this machine.

## What is left to the builder

- Exact test names and placement are fixed in the plan.
- `cargo test --locked --lib` targeted filters for each task.
