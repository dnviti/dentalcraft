# Handoff 2026-11-20: Settings, simple mode, print plan

## State
- Work lives in isolated worktrees, branch `feat/settings-advanced` (from `origin/main`), **not committed**:
  `/var/tmp/dc-settings/{dentalcraft-core,dentalcraft-aligners,dentalcraft-app}`.
  The superproject working trees were left alone: another session works there on `feat/remove-scans`.
- `/var/tmp/dc-settings/.cargo/config.toml` is a copy of the superproject one (the `[patch]` points to the worktrees).
- `Cargo.lock` in the app/aligners worktrees is rewritten by the patch: `git checkout -- Cargo.lock` before committing.
- Release binaries for testing: `/var/tmp/dc-settings/target-release/release/{dentalcraft,dentalcraft-cli}`.

## What changed
- core `dc-module-api`: `advanced_ui(ctx)` / `set_advanced_ui(ctx, on)`, the UI flag read by every inspector.
- app:
  - `dc-app`:
    - `Settings.advanced` (default false, persisted in `settings.json`).
    - New Settings dialog (`settings_dialog.rs`: language, theme, advanced switch, updates, diagnostics).
    - Gear button on Home and in the workspace top bar.
    - The account menu lost theme/updates/diagnostics and now has "Settings…".
  - Commands `app.settings.get` / `app.settings.set {advanced}`:
    - over the bridge, implemented in `dc-app/src/control.rs`;
    - headless, in `dc-diagnostics/src/settings.rs` and `dc-cli`.
  - `dc-workspace`:
    - every inspector is gated (ESSENTIAL always, the rest only with advanced on);
    - the next step gets a "Next" pill in the menu and a "Next step" badge in the inspector;
    - `Workspace::next_step` delegates to `menu::next_step`;
    - the status bar readouts are advanced-only.
  - `dc-scan-ui`: in simple mode the popup steps are 1 Acquisition, 2 Surface, 3 Import; point cloud, surface tools, readouts and acquisition settings are advanced.
- aligners `dca-module`: Find the teeth shows a one-line summary in simple mode; study-model settings are advanced.
- Hidden values stay in effect when advanced is switched off (decision: no reset).

## Verified
- Per-crate fmt/clippy/tests by the workers; full app gate run at integration.
- Live, in a second instance (port 47802, own XDG dirs, a copy of `sonia-verify.dcprj`):
  - simple vs advanced on Final position and Export for printing;
  - the Next pill;
  - `app.settings.get/set` and persistence.
- Screenshots: `/var/tmp/dc-flow-settings/0*.png`.
- Not verified visually: the Settings dialog itself (the bridge cannot click; covered by egui_kittest tests in `dc-app/tests/settings.rs`).

## Next steps
1. Commit per repo (core → aligners → app), PRs, `ci-local.sh --pr`, merge, release-please, pin bumps.
   This needs a core release first (app/aligners use `dc_module_api::advanced_ui`).
   Then rebase/merge with `feat/remove-scans`: conflicts expected in `dc-workspace` `ui.rs`, `select.rs`, `view.rs`, `bite.rs`, `manual.rs`, `workspace.rs`.
2. Website: describe Settings and the simple mode in the next release's "What's new".
3. Print: `docs/plan/PRINT-PLAN.md`; M1 (read-only discover + connect) can be verified on the real printer (192.168.128.143, SDCP V3.0.0, fw V1.5.6). Open questions are listed at the end of the plan.
