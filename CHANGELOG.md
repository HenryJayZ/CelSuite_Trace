# Changelog

All notable changes to **CelSuite - Trace** are documented in this file.

## [v2612.21.0] - 2026-12-21

### Added
- Public release repository with pastel-pink CelWeave artwork: `banner.webp`, `icon.webp`, `wallpaper.webp` and `banner_footer.webp` generated from the wallpaper.
- Release documentation covering the Cel.Trace task manager, hibernation engine, storage cleaner, battery tools, privacy audit, widgets and optional cloud sync.
- Policy unit tests and an Android instrumentation walkthrough that captures every screen, onboarding step, cleaner tab and Tools panel.

### Fixed
- **Hibernation safety:** the Awake Selector no longer pre-selects the whole installed app list; only apps with real runtime evidence start checked. Core/persistent/unsafe apps are locked from selection, "Select Safe" only picks safe user/recommended apps, One-Tap Boost uses explicit picks or safe candidates, automatic widgets only act on active safe apps, and Cel.Trace can no longer freeze itself.
- **Hibernation engine:** added a Settings watchdog so a batch can never stall; Shizuku shell invocations are quoted and pipe-safe; Shizuku batches record respawn history; duplicate stop callbacks are ignored.
- **Cleaner safety:** photo compression now preserves EXIF orientation and never writes JPEG bytes into `.png`/`.webp` filenames (JPEGs are replaced atomically; PNG/WebP become sibling `.jpg` files). Duplicate groups keep the sharpest/largest copy unflagged. Downloads, DCIM, Pictures, Documents, Music, Movies, WhatsApp and Telegram folders are skipped by the auto-junk crawler; APK installers and leftover app folders require explicit review.
- **Cleaner accuracy:** Auto-Clean respects per-item selections, undeleted files remain visible in the list, app cache folders keep their directory while clearing contents, and protected top-level user folders are guarded during deletion.
- **Telemetry honesty:** CPU load shows `N/A` when `/proc/stat` and cpufreq are restricted instead of inventing a fake percentage; the RAM Inspector no longer fabricates placeholder processes; RAM reclaimed is measured from actual availability changes.
- **Battery & background services:** battery profiles apply off the main thread and only once per threshold crossing; foreground service and widget updates are guarded against OEM/Android 16 restrictions; `QuickActionActivity` is no longer exported.
- **System & Tools:** status-bar icons switch to light ink in dark mode; Tools content scroll resets when switching sections; risky overlay detection uses AppOps instead of permission flags; the network socket panel renders readable cards with a restriction notice; shared `AppImpact` system detection includes updated system apps.
- **GUI polish:** glass heading cards improve Welcome onboarding contrast; Cleaner tabs use a balanced 2×2 grid; Apps sorting uses a 3-way segmented control; disabled buttons are visually dimmed; primary buttons use theme-aware high-contrast ink; empty states added for Apps and Awake Selector; Tools theme swatches fit in one five-column row; device specs wrap long values; respawn sheet scrolls.

### Changed
- Source version bumped to `v2612.21.0` (versionCode 2612210) from the original `v2612.12.0` baseline.
- Debug-signed `CelSuiteTrace-v2612.21.0-debug.apk` published to Releases after verification.

### Verification
- `gradle :app:assembleDebug :app:testDebugUnitTest` — passed.
- Firebase Test Lab Robo test on Android 16 (MediumPhone.arm, API 36) — passed with no crashes.
- Firebase Test Lab instrumentation walkthrough capturing 25 screens on Android 16 — passed (2/2 test cases).
