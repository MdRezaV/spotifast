# SpotX Patch Port Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Port the applicable SpotX-Bash behaviors (hide non-music on Home, block local logging, block automatic updates) into the `MdRezaV/spotifast` fork.

**Architecture:** Add two opt-out settings (`hide_podcasts`, `write_logs`) with defaults matching SpotX, gate the Home podcast shelf and its loading, make logger setup read settings first, and repoint/clamp the updater to the fork.

**Tech Stack:** Rust 1.98, egui/fastframe, existing `Settings` JSON, fastframe-log, librespot.

**Spec:** `docs/superpowers/specs/2026-12-29-spotx-patches-design.md`

## Global Constraints

- Do not implement free-tier playback, DRM/auth bypasses, or fake developer-mode/experimental toggles.
- Do not edit `assets/i18n/*.po` or `assets/i18n/spotifast.pot`; new gettext strings fall back to English.
- New settings must deserialize to the SpotX defaults when missing from an existing `settings.json`.
- Keep existing tests passing; run targeted tests per task and a final broader check.

## Review Focus

- Existing `settings.json` files with `check_for_updates: true` / `update_automatically: true` must still end up disabled after `Settings::load`.
- Turning `hide_podcasts` off at runtime must bring the Home shelf back on the next Home load.
- Updating the fork must never fetch upstream `crmne/spotifast` release files.
- `--verbose` must still produce stderr logging when `write_logs` is off.
- Missing new fields in older settings JSON must not reset the whole file.

---

### Task 1: Settings fields, defaults and load clamps

**Files:**
- Modify: `src/settings.rs`

**Interfaces:**
- Consumes: existing `Settings` struct with `#[serde(default)]` and `impl Default for Settings`.
- Produces: `Settings.hide_podcasts: bool` (default `true`), `Settings.write_logs: bool` (default `false`), default `check_for_updates = false`, default `update_automatically = false`, and `Settings::load` forcing both update flags `false`.

- [ ] **Step 1: Write the failing test**

Add to the `mod tests` in `src/settings.rs`:

```rust
#[test]
fn spotx_patch_defaults_apply_to_new_and_old_settings_files() {
    let defaults = Settings::default();
    assert!(defaults.hide_podcasts);
    assert!(!defaults.write_logs);
    assert!(!defaults.check_for_updates);
    assert!(!defaults.update_automatically);

    let missing: Settings = serde_json::from_str("{}").unwrap();
    assert!(missing.hide_podcasts);
    assert!(!missing.write_logs);

    let dir = std::env::temp_dir().join(format!("spotifast-spotx-{}", std::process::id()));
    let _ = std::fs::create_dir_all(&dir);
    let path = dir.join("settings.json");
    std::fs::write(
        &path,
        r#"{"check_for_updates":true,"update_automatically":true,"hide_podcasts":false,"write_logs":true}"#,
    )
    .unwrap();
    let loaded = Settings::load(&path);
    let _ = std::fs::remove_dir_all(&dir);
    assert!(!loaded.check_for_updates);
    assert!(!loaded.update_automatically);
    assert!(!loaded.hide_podcasts);
    assert!(loaded.write_logs);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test --locked --lib settings::tests::spotx_patch_defaults_apply_to_new_and_old_settings_files`
Expected: compile failure (`hide_podcasts` / `write_logs` missing).

- [ ] **Step 3: Implement in `src/settings.rs`**

In `pub struct Settings` (near `pub home: HomeSettings`):

```rust
/// Hide the podcasts, episodes and audiobooks Home shelf (SpotX-style).
pub hide_podcasts: bool,
/// Write local diagnostic and panic log files. Off by default in this fork.
pub write_logs: bool,
```

In `impl Default for Settings`, add near `home: HomeSettings::default()`:

```rust
hide_podcasts: true,
write_logs: false,
```

Change update defaults:

```rust
check_for_updates: false,
update_automatically: false,
```

In `Settings::load`, right before returning `settings`, force the update flags:

```rust
// Fork patch: SpotX-style update blocking. Saved "true" values do not re-enable it.
settings.check_for_updates = false;
settings.update_automatically = false;
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test --locked --lib settings::tests`
Expected: all settings tests pass.

- [ ] **Step 5: Commit**

```bash
git add src/settings.rs
git commit -m "Add SpotX patch settings and block update flags on load"
```

---

### Task 2: "SpotX patches" Settings section

**Files:**
- Modify: `src/ui/settings.rs`
- Test: `src/demo.rs`

**Interfaces:**
- Consumes: `Settings.hide_podcasts`, `Settings.write_logs` from Task 1; existing `section`, `RowText`, `filtered_row`, `widgets::switch`, `settings_text` test helper.
- Produces: searchable "SpotX patches" section before "Updates" with switches labeled "Hide podcasts, episodes and audiobooks" and "Write diagnostic logs".

- [ ] **Step 1: Write the failing test**

Add to `src/demo.rs` tests, near other settings tests using `settings_text`:

```rust
#[test]
fn spotx_patch_settings_are_listed_under_spotx() {
    let (ctx, mut app) = accessible_app("spotx-settings");
    let text = settings_text(&ctx, &mut app, "SpotX");
    for label in [
        "SpotX patches",
        "Hide podcasts, episodes and audiobooks",
        "Write diagnostic logs",
    ] {
        assert!(text.iter().any(|t| t == label), "missing {label}: {text:?}");
    }
    let tree = accessible_frame(&ctx, &mut app, vec![]);
    let hide = accessible_node(&tree, "Hide podcasts, episodes and audiobooks", Role::Switch);
    accessible_frame(
        &ctx,
        &mut app,
        vec![accessible_action(hide, AccessibleAction::Click, None)],
    );
    assert!(!app.settings.hide_podcasts);
    let tree = accessible_frame(&ctx, &mut app, vec![]);
    let logs = accessible_node(&tree, "Write diagnostic logs", Role::Switch);
    accessible_frame(
        &ctx,
        &mut app,
        vec![accessible_action(logs, AccessibleAction::Click, None)],
    );
    assert!(app.settings.write_logs);
    app.backend.shutdown();
}
```

Note: `accessible_frame` needs the settings filter active; mirror how `settings_text` leaves the filter set, or run `settings_text` first. Check imports (`Role`, `AccessibleAction`) already used in demo tests.

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test --locked --lib --features demo spotx_patch_settings_are_listed_under_spotx`
Expected: assertion failure missing "SpotX patches".

- [ ] **Step 3: Add the section in `src/ui/settings.rs`**

Insert immediately before `let updates = gettext(locale, "Updates");` inside `pub fn show`:

```rust
let patches = gettext(locale, "SpotX patches");
let hide_podcasts = gettext(locale, "Hide podcasts, episodes and audiobooks");
let write_logs = gettext(locale, "Write diagnostic logs");
let patch_rows = [
    RowText::new(
        hide_podcasts.clone(),
        gettext(locale, "Hides the podcasts shelf on Home and stops loading it."),
    ),
    RowText::new(
        write_logs.clone(),
        gettext(locale, "Keeps local log files for troubleshooting. Nothing is uploaded."),
    ),
];
if section_matches(&needle, &patches, &patch_rows) {
    any_visible = true;
    section(ui, &palette, &patches, |ui| {
        filtered_row(ui, &palette, &needle, &patches, &patch_rows[0], |ui| {
            if widgets::switch(ui, &palette, &hide_podcasts, &mut app.settings.hide_podcasts)
                .changed()
            {
                changed = true;
            }
        });
        filtered_row(ui, &palette, &needle, &patches, &patch_rows[1], |ui| {
            if widgets::switch(ui, &palette, &write_logs, &mut app.settings.write_logs).changed() {
                changed = true;
            }
        });
    });
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test --locked --lib --features demo spotx_patch_settings_are_listed_under_spotx`
Expected: PASS. Also run `cargo test --locked --lib --features demo settings` or nearby settings tests if they exist.

- [ ] **Step 5: Commit**

```bash
git add src/ui/settings.rs src/demo.rs
git commit -m "Add SpotX patches section to Settings"
```

---

### Task 3: Hide the Home podcasts shelf and skip its loading

**Files:**
- Modify: `src/ui/home.rs`
- Modify: `src/app.rs`
- Test: `src/demo.rs`, `src/app.rs`

**Interfaces:**
- Consumes: `Settings.hide_podcasts` from Task 1; existing `ui::home::podcasts`, `App::load_home`, `App::request_home_episodes`, `app.backend.take_home_episode_requests()`.
- Produces: `hide_podcasts == true` hides the "Your podcasts" Home shelf and prevents Home from requesting episodes for it.

- [ ] **Step 1: Write the failing tests**

In `src/demo.rs`, next to `the_home_podcast_shelf_shows_saved_podcasts_only`:

```rust
#[test]
fn the_home_podcast_shelf_obeys_hide_podcasts() {
    let (ctx, mut app) = accessible_app("home-podcasts-hidden");
    let view = crate::ui::home::show;
    let has = |painted: &[(String, egui::Rect)], wanted: &str| {
        painted.iter().any(|(text, _)| text == wanted)
    };
    let painted = {
        view_frame(&ctx, &mut app, vec![], view);
        view_frame(&ctx, &mut app, vec![], view)
    };
    assert!(has(&painted, "Your podcasts"));
    app.settings.hide_podcasts = true;
    let painted = view_frame(&ctx, &mut app, vec![], view);
    assert!(!has(&painted, "Your podcasts"));
    assert!(has(&painted, "Your top artists"));
    app.settings.hide_podcasts = false;
    let painted = view_frame(&ctx, &mut app, vec![], view);
    assert!(has(&painted, "Your podcasts"));
    app.backend.shutdown();
}
```

In `src/app.rs` tests, next to `home_podcasts_are_read_at_most_hourly_unless_refreshed`:

```rust
#[test]
fn hidden_home_podcasts_never_request_episodes() {
    use crate::api::models::{Page as ApiPage, SavedShow};
    let mut app = test_app("home-podcasts-hidden");
    app.settings.hide_podcasts = true;
    app.load_home(false);
    app.handle_api(ApiResponse::SavedShows {
        offset: 0,
        result: Ok(ApiPage {
            items: vec![SavedShow {
                show: Show {
                    id: "s0".into(),
                    uri: "spotify:show:s0".into(),
                    ..Show::default()
                },
                ..SavedShow::default()
            }],
            total: 1,
            limit: 50,
            offset: 0,
            next: None,
        }),
    });
    assert!(app.backend.take_home_episode_requests().is_empty());
    assert!(app.home.podcasts_asked.is_none());
    app.backend.shutdown();
    let _ = std::fs::remove_dir_all(app.dirs.config.parent().unwrap());
}
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `cargo test --locked --lib --features demo the_home_podcast_shelf_obeys_hide_podcasts`
Run: `cargo test --locked --lib hidden_home_podcasts_never_request_episodes`
Expected: both fail (shelf still shown / request still sent).

- [ ] **Step 3: Implement gating**

`src/ui/home.rs` inside `show`, change `podcasts(app, ui);` to:

```rust
if !app.settings.hide_podcasts {
    podcasts(app, ui);
}
```

`src/app.rs` in `load_home`, wrap the final Home podcast block:

```rust
if !self.settings.hide_podcasts {
    if self.library.shows.loaded_once {
        self.request_home_episodes(force);
    } else if !self.library.shows.loading && self.library.shows.error.is_none() {
        self.load_more(Page::Podcasts);
    }
}
```

`src/app.rs` at top of `request_home_episodes`:

```rust
if self.settings.hide_podcasts {
    return;
}
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cargo test --locked --lib --features demo the_home_podcast_shelf_obeys_hide_podcasts`
Run: `cargo test --locked --lib hidden_home_podcasts_never_request_episodes`
Run also existing related tests: `cargo test --locked --lib --features demo home_podcast` and `cargo test --locked --lib home_podcasts`.

- [ ] **Step 5: Commit**

```bash
git add src/ui/home.rs src/app.rs src/demo.rs
git commit -m "Hide Home podcast shelf and skip episode requests when patched"
```

---

### Task 4: Logging off by default, opt-in from Settings

**Files:**
- Modify: `src/entrypoint.rs`

**Interfaces:**
- Consumes: `Settings.write_logs` from Task 1; existing `fastframe_log::Logging` builder (`.filter`, `.file`, `.max_file_size`, `.panic_log`, `.panic_message`, `.init`).
- Produces: when `settings.write_logs` is false, `Logging::init` runs with filter `"off"` (unless `--verbose`) and without `.file(...)` or `.panic_log(...)`; when true, behavior matches upstream (log file + panic log).

- [ ] **Step 1: Implement in `src/entrypoint.rs`**

Move `let mut settings = settings::Settings::load(&dirs.settings_file());` above the `fastframe_log::Logging::new(...)` block and delete the old declaration near `if guarded`.

Replace the logging setup with:

```rust
let logging_on = settings.write_logs || cli.verbose;
let mut logging = fastframe_log::Logging::new("spotifast", env!("CARGO_PKG_VERSION"))
    .filter(if logging_on { default_filter } else { "off" });
if settings.write_logs {
    logging = logging
        .file(dirs.log_file())
        .max_file_size(10 * 1024 * 1024)
        .panic_log(dirs.panic_log())
        .panic_message(fastframe_log::PanicMessage::Redacted(
            fastframe_log::redact::links,
        ));
}
if let Err(error) = logging.init() {
    eprintln!("not logging: {error}");
}
```

- [ ] **Step 2: Verify compilation**

Run: `cargo check --locked --all-targets --features demo`
Expected: success.

- [ ] **Step 3: Commit**

```bash
git add src/entrypoint.rs
git commit -m "Make diagnostic log files opt-in via write_logs"
```

---

### Task 5: Repoint updater to the fork

**Files:**
- Modify: `src/updates.rs`

**Interfaces:**
- Consumes: existing `DOWNLOADS` const and `UpdateConfig::new(owner, repo, ...)` in `CONFIG`.
- Produces: update source and release download URLs use `MdRezaV/spotifast` instead of `crmne/spotifast`.

- [ ] **Step 1: Write the failing test update**

In `src/updates.rs` test `the_release_flatpak_is_downloaded_then_installed`, change both expected URLs from
`https://github.com/crmne/spotifast/releases/download/...` to
`https://github.com/MdRezaV/spotifast/releases/download/...`.

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test --locked --lib updates::tests::the_release_flatpak_is_downloaded_then_installed`
Expected: FAIL, expected fork URL, got upstream URL.

- [ ] **Step 3: Implement in `src/updates.rs`**

Change:

```rust
const DOWNLOADS: &str = "https://github.com/MdRezaV/spotifast/releases/download";
```

and in `CONFIG`:

```rust
    ..UpdateConfig::new(
        "MdRezaV/spotifast",
        "Spotifast",
        "spotifast",
        env!("CARGO_PKG_VERSION"),
    )
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cargo test --locked --lib updates::tests`
Expected: pass.

- [ ] **Step 5: Commit**

```bash
git add src/updates.rs
git commit -m "Point update source at the fork repository"
```

---

### Task 6: Final verification

- [ ] **Step 1: Format and lint**

Run: `cargo fmt --all --check`
If formatting is needed: `cargo fmt --all` then re-run check.
Run: `cargo clippy --locked --all-targets --features demo -- -D warnings` (at minimum check our touched files compile without warnings).

- [ ] **Step 2: Run targeted test suites**

Run:
```bash
cargo test --locked --lib settings::tests
cargo test --locked --lib updates::tests
cargo test --locked --lib --features demo the_home_podcast_shelf
cargo test --locked --lib --features demo spotx_patch
cargo test --locked --lib home_podcasts
```

- [ ] **Step 3: Commit any formatting/doc changes**

```bash
git status
git add docs/superpowers/specs/2026-12-29-spotx-patches-design.md docs/superpowers/plans/2026-12-29-spotx-patches.md
git commit -m "Document SpotX patch port design and plan"
```
