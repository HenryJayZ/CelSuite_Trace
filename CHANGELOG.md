# Changelog

All notable changes to **CelSuite - Trace** are documented in this file.

## [v2612.23.0] - 2026-12-24

### Added (Rust PC edition)
- **Zoom controls:** top-bar `− / % / +` pill, `Ctrl +`, `Ctrl -`, `Ctrl 0` reset and `Ctrl + mouse wheel`; default zoom is 112% for comfortable reading. Saved to `~/.config/celtrace/settings.conf`.
- **Soft UI audio:** synthesized warm chimes and a gentle airy tab sound (replacing the old whoosh) with a top-bar mute toggle.
- **Real app icons:** Apps page resolves freedesktop icon themes (PNG/SVG/XPM rasterised via gdk-pixbuf-thumbnailer, rsvg-convert or ImageMagick) with an on-disk cache and letter-avatar fallback.
- **Collapsible sidebar:** collapse to an icon-only rail with tooltips; sidebar order is now Dashboard, Processes, Hogs, Services & Startup, SYSTEM dropdown (Hardware → Camera), Apps, Storage Analyzer, Cleaner, Malware Guard, Benchmark.
- **Network monitor:** Download now / Upload now tiles, live download & upload sparkline charts, Total download / Total upload from kernel interface counters since boot (continues while the app is closed — no tray/dock required).
- Renamed **Virus Guard → Malware Guard** in the PC editions.

### Fixed (Rust PC edition)
- Long kernel command lines in System Info / Hardware cards no longer overflow their cards into neighbouring columns; monospace text is clipped to the card width and long values truncate cleanly.
- Hogs score column alignment cleaned up.
- App icons, zoom, audio toggle and sidebar state persist between launches.

### Verification
- **15 → 18 cargo tests** passing (including WAV synthesis/levels).
- **All 16 pages screenshotted under Xvfb** at default zoom, plus collapsed-sidebar and 130% zoom layouts verified.
- Linux x86_64 and Windows x86_64 release binaries built.

## [v2612.21.3] - 2026-12-23

### Added
- **Per-app internet usage** on Android, the PySide6 PC edition **and** the new Rust PC edition: separate download/upload speeds, session totals that persist until you press Reset, and sorting by ↓ speed, ↑ speed, ↓ total or ↑ total - built for spotting hidden processes that use the network. Android reads per-UID TrafficStats, the PC editions parse per-socket TCP_INFO counters from `ss -i`.
- **Rust PC edition foundation** (`pc-rust/`, egui/eframe 0.38 with the glow renderer): liquid-glass shell with all 16 pages, a live Dashboard (CPU graph, per-core bars, RAM/swap, disk/network rates, uptime), CPU Analysis, Network (internet usage table) and Hardware / System Info pages fed by a new Rust inventory collector (`/proc`, `/sys`, DMI, hwmon, power supply, mounts, interfaces, cameras).
- Rust collectors for `/proc/stat` CPU deltas, memory/swap, disk/network rates, per-process network usage, hardware inventory, apps, storage, cleaner, services, security heuristics and benchmark, with **15 unit tests**.
- **Every Rust PC page is live**: Processes (search, sort, context actions, details), Hogs, CPU Analysis, Sensors, Battery & Power, Network, Camera, Apps, Storage Analyzer, Cleaner, Services & Startup, Virus Guard and Benchmark.
- **Animated liquid-glass Rust UI**: drifting wallpaper, ambient glow orbs, animated sidebar pill, page fade/slide transitions, hover glass cards, glowing ring gauges, gradient charts and toasts; wallpaper, icon and Inter font are embedded in the binary.
- **Windows x86_64 binary** for the Rust PC edition (cross-compiled with the native `sysinfo` backend).

### Fixed
- **Screen-lock summoning**: retired automatic screen-off hibernation (onboarding no longer defaults it on), stopped the legacy screen-off monitor, and blocked hibernate launches while the keyguard is locked so Trace never opens Settings or freezes apps by itself when the screen locks.

### Changed
- Version bumped to `v2612.21.3` (versionCode 2612213) across Android, the PySide6 PC edition and the Rust PC edition.

### Verification
- Android build + unit tests passed; Firebase Test Lab instrumentation walkthrough on Android 16 (API 36).
- PC (PySide6): 34 pytest tests + 18-page offscreen UI smoke.
- PC (Rust): 11 cargo tests; the GUI was rendered under Xvfb for visual verification of Dashboard, CPU Analysis, Network and Hardware pages.

## [v2612.21.2] - 2026-12-21

### Added
- **Wind whoosh sound** on tab changes (Android + PC), synthesized from band-limited noise with a sweeping filter and a 140 ms rate limit so repeated taps stay airy instead of annoying.
- **Floating Stop control:** a large ✕ STOP bubble at the top-right above other apps while freezing, plus an ongoing notification with a backup “Stop freezing” action.
- **Storage Analyzer (Android + PC):** explorable folder browser with recursive sizes, sort by size/name/date, “largest files” scan, per-entry actions (open with the default app through FileProvider, share, delete with guards).
- **Protected-apps override** in the Awake selector with an explicit risk warning.
- **Keyguard feature controls** in Device Admin (camera, notifications, fingerprint, trust agents).
- Shizuku-aware actions: refresh privileged telemetry, auto-launch the installed Shizuku fork, detect forks by package name.
- Real per-process RAM through Shizuku `dumpsys meminfo` when the OS hides other processes.

### Changed
- Bottom navigation is now **Cleaner · Apps · Home · Trace · Settings**; the Awake selector moved into the Home rocket (no separate tab).
- The Settings section rail floats and collapses with animation, giving settings content the full width.
- The Awake selector header auto-hides while scrolling and Select Safe / Respawn are floating buttons.
- Benchmarks average multiple rounds instead of one noisy run.
- Apps list redesigned CCleaner-style: compact rows, tap for details, right-side check circles, select-all, icon actions.

### Fixed
- Freezing could stop after one app or half the batch and report success; it now retries each Force-Stop up to 3 times, ignores stale callbacks, only targets running packages and has a watchdog. Late callbacks can no longer restart a finished session.
- Device Admin activation now falls back to Security settings when the activation screen is missing.
- Accessibility Settings under the service opens the app's Settings tab instead of the dashboard.
- Usage Access is re-checked on resume, so the grant bubble disappears without a manual refresh.
- Photo Advisor reports permission problems and empty results instead of doing nothing; its disclaimer now sits above the actions.
- Single-app uninstall no longer says “batch queue completed”.
- Virus findings can be ignored; reply feedback for uninstalls refreshed the list.
- Security posture rows open the matching Android setting.

## [v2612.21.1] - 2026-12-21

### Added
- **Trace Monitor tab** — a full DevCheck-inspired on-device hardware and telemetry suite built into CelSuite Trace:
  - **Dashboard:** live CPU load graph with per-core frequencies, battery, network, apps, display, RAM & storage donuts, six quick tiles (Tests, Tools, My Device, Monitors, Benchmarks, Battery monitor), Trace Guardian heal/virus/hog shortcuts and a device uptime/deep-sleep card.
  - **Hardware:** processor clusters, marketing name/ABI/governor, GPU (OpenGL ES / Vulkan via EGL), display modes/HDR/density, memory & swap/ZRAM, storage breakdown and mountable disk partitions, audio devices/codecs, Bluetooth capability checks and other hardware support flags.
  - **System:** device identity, Android/OS build details, update flags (Treble, Mainline, dynamic partitions, A/B updates), security (AVB, bootloader lock, dm-verity, SELinux, root detection, build tags), runtime, environment and Widevine/ClearKey DRM properties.
  - **Battery:** live percentage/status/remaining estimate, temperature/voltage/current/power, current history graph, capacity/health/charge-counter/cycle info and a System Monitor with current/voltage/level graphs.
  - **Network:** active transport, carrier, link speed, signal bars/dBm/ASU, Ethernet, Wi-Fi hardware support checks, mobile connection/APN/interface/IPv4/IPv6/DNS/subnet/gateway details, SIM cards and opt-in public IP lookup.
  - **Apps:** User / System / All filter, search, Name / Size / Date sort and installed app list with sizes.
  - **Camera:** per-lens summary cards (main/front), full Camera2 details sheet (sensor size, pixel size, 35mm equivalent, crop factor, field of view, shutter speed, ISO range, capabilities, exposure/autofocus/white-balance/scene modes) and video profiles/EIS/high-speed flags.
  - **Sensors:** complete Android sensor list with wake-up badges and detail cards (manufacturer, type, resolution, range, power, version).
  - **CPU Analysis:** processor/cluster breakdown, `/proc/cpuinfo` and CPU Times raw viewers, efficiency/performance relative metrics and per-core type/vendor/revision/frequency/governor rows.
- **Trace Guardian (Virus & Privacy Guard):** offline heuristic scan of installed apps and APK files for accessibility + overlay + SMS combinations, side-loaded Device Admin apps, notification-listener abuse, hidden sensitive apps, debuggable/outdated targets and untrusted installers, with severity badges, reasons, security posture checklist (bootloader, SELinux, root, screen lock, ADB, developer options) and App Info / Uninstall actions.
- **Hardware Hogs monitor:** thermal status, CPU load, RAM/swap pressure, top RAM processes, usage-access prompt and ranked heavy apps based on storage, RAM, foreground screen time, network traffic and battery-heavy permissions.
- **Heal Phone:** one-tap sweep of safe junk caches plus background RAM trim with live toast summary.
- **Diagnostics & Benchmarks:** interactive vibration, chime and display color tests, automatic system health checks, and a local CPU/memory/storage benchmark.
- **Two downloadable builds:** debug APK and a minified, resource-shrunk normal release APK signed with the same debug key so either can be installed/updated independently while keeping every feature.

### Changed
- Version bumped to `v2612.21.1` (versionCode 2612211).
- Added `ACCESS_WIFI_STATE` and `VIBRATE` normal permissions; Bottom navigation now includes a Trace tab alongside Awake, Cleaner, Home, Apps and Tools.
- Removed unused Material Icons dependencies and enabled R8 minification + resource shrinking for the normal release build to cut APK size dramatically.
- Documented restricted fields honestly as `Not exposed by OS` / `Restricted` instead of inventing values where Android 16 blocks privileged access.

### Verification
- Gradle unit tests (including Threat Heuristics policy tests) + Debug/Release builds passed.
- Firebase Test Lab instrumentation walkthrough capturing all original screens plus every Trace Monitor screen/scroll state on Android 16 (API 36).
- Firebase Test Lab Robo smoke test on the minified release build.

### PC Edition (Linux)
- Added the CelSuite Trace PC app under `pc/` (Python 3 + PySide6 + psutil): 17 pages covering dashboard, processes, hogs, hardware, system info, CPU analysis, sensors, battery/power, network, camera, apps, cleaner, services & startup, uninstaller, virus guard, diagnostics and benchmark.
- Process manager with details (files, sockets, environment, cgroup) and guarded actions (terminate/kill/kill tree/suspend/resume/renice/ionice/affinity).
- Trace Guardian heuristics for temp-path execution, deleted binaries, miner patterns, kernel-thread masquerading, hidden processes, risky startup commands, world-writable PATH entries and `ld.so.preload`, with kill/quarantine.
- Storage cleaner with protected-path guards, safe-by-default selection and a restorable trash for review items.
- 27 unit tests, an offscreen UI smoke driver and a page screenshot renderer; verified on Ubuntu 24.04 with Qt 6.12 offscreen.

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
