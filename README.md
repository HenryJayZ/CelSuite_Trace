<div align="center">

<img src="icon.webp" alt="CelSuite Trace Logo" width="130" height="130" />

# CelSuite - Trace

**Hyper-animated pastel-pink Liquid Glass Android task manager, web-verified hibernator, deep junk cleaner, battery profiler and multi-device stats suite.**

[![Release](https://img.shields.io/github/v/release/HenryJayZ/CelSuite_Trace?style=for-the-badge&color=ec4899)](https://github.com/HenryJayZ/CelSuite_Trace/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android-ec4899?style=for-the-badge)](#-downloads--releases)
[![Language](https://img.shields.io/badge/Language-Kotlin%20%2B%20Compose-7f52ff?style=for-the-badge)](https://developer.android.com/kotlin)
[![UI](https://img.shields.io/badge/UI-Liquid%20Glass-d946ef?style=for-the-badge)](#-liquid-glass-interface)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](LICENSE)

<br/><br/>

<img src="banner.webp" alt="CelSuite Trace Banner" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br/>

</div>

---

## 🌸 Overview

**CelSuite - Trace** (also known as **Cel.Trace**) is a local-first Android utility suite for people who want to see what is eating their battery, RAM and storage, and do something about it quickly. It combines a pastel-pink **Liquid Glass** dashboard, an awake-app hibernation engine, a deep storage cleaner, a battery profiler with Shizuku support, a permission and network audit, and optional Google/Firebase sync for themes, whitelist and lifetime optimization stats.

The app runs its checks on-device. Permissions are user-controlled, there are no ads or third-party analytics, and the optional cloud sync only stores the settings and stats you choose to sync. The full source lives separately at [HenryJayZ/CelSuite_Trace_Source-Code](https://github.com/HenryJayZ/CelSuite_Trace_Source-Code).

---

## 📦 Downloads & Releases

All verified Android packages are published under the Releases tab. Source code lives separately at [HenryJayZ/CelSuite_Trace_Source-Code](https://github.com/HenryJayZ/CelSuite_Trace_Source-Code).

👉 **[Download the Latest Release](https://github.com/HenryJayZ/CelSuite_Trace/releases/latest)**

| Platform | Edition | Format | Description |
| :--- | :--- | :--- | :--- |
| 📱 **Android** | Normal (minified) | `.apk` (~4.6 MB) | Recommended. R8-minified + resource-shrunk build with every feature intact |
| 📱 **Android** | Debug | `.apk` (~21 MB) | Full debug build for inspection and testing |

Both APKs are signed with the same debug key so either one can be installed and updated independently without uninstalling.

The **PC Edition** (Linux desktop, Python + Qt) ships as source in the same release: `CelSuiteTrace-PC-v2612.21.1-source.tar.gz`.

Current release: `v2612.21.3` (versionCode 2612213). Both a **debug APK** and a **small minified normal release APK** are attached to the [v2612.21.3 release](https://github.com/HenryJayZ/CelSuite_Trace/releases/tag/v2612.21.3) with all features intact and the same signing key, next to the PC edition source. Verified with Gradle unit tests plus Firebase Test Lab instrumentation walkthrough on Android 16 (API 36). See [CHANGELOG.md](CHANGELOG.md) for the full fix list.

---

## ✨ Feature Highlights

- 🌸 **Pastel-Pink Liquid Glass Interface:** smoky translucent glass cards, bright high-contrast ink, animated pink glow, floating pill navigation, custom wallpaper support, dark glass mode and calm chime sounds.
- 🛰️ **Trace Monitor (DevCheck-style):** live dashboard, hardware/GPU/display/memory/storage/audio panels, system/build/security/DRM info, battery health & graphs, Wi-Fi/mobile/SIM network details, app browser, Camera2 lens breakdowns, full sensor catalog and CPU cluster analysis.
- 🦠 **Trace Guardian — Virus & Privacy Guard:** offline heuristic malware/privacy scan for installed apps & APK files, security posture checks and one-tap **Heal Phone** (cache sweep + RAM trim).
- 🔥 **Hardware Hogs Monitor:** thermal pressure, RAM/swap, top RAM processes and ranked heavy apps by storage, screen time, network and battery risk, plus interactive diagnostics and local benchmarks.
- 💤 **Hibernate & Lock:** select awake background apps and force-stop them with one tap, with a whitelist for protected apps and a web-verified system guard that skips critical OS packages before Force-Stop.
- 🖥️ **Screen-Off Auto-Hibernate:** optional foreground monitor that sleeps non-whitelisted apps when the screen turns off.
- 🧹 **Deep Storage Cleaner:** Deep Junk, Large Files, Photo Advisor and scheduled cleaning with WorkManager, plus safe cache/temp cleanup rules.
- 🔋 **Battery Profiler & Super Battery Saver:** battery and temperature telemetry, configurable thresholds, optional system Battery Saver automation, and Shizuku / `WRITE_SECURE_SETTINGS` shortcuts.
- 🧠 **Awake Apps & Process Control:** live process scanning, per-app hibernation selections, relaunch tracking, app search and installed-app audit.
- 🛡️ **System Guard & Privacy Audit:** whitelist safe system apps, inspect risky permissions, view active network sockets and run a permission setup wizard.
- 📊 **Lifetime Stats & Home Tiles:** optimization counters, storage/CPU/RAM/battery bento tiles and customizable dashboard widgets.
- 🧩 **7 Home Screen Widgets:** Freeze Selected, Freeze & Lock, Clear Caches, Caches & Lock, Clear RAM, Turbo All-in-One, and Turbo & Lock.
- ☁️ **Optional Cloud Sync:** Google Sign-In and Firebase Firestore sync for themes, whitelist, preferences and optimization stats; the app stays fully usable offline.
- 🧪 **Device Hardware Specs:** CPU, memory, storage, display, battery and system information in the Tools > Specs panel.

---

## 🖥️ PC Edition (Linux)

Two desktop editions live in the source repository:

- `pc/` - the complete PySide6 edition (Qt 6, all 18 pages).
- `pc-rust/` - the new native Rust edition (egui/eframe with the OpenGL renderer), built for speed and a tiny binary. It already has the liquid-glass shell with all 16 pages, a live dashboard, CPU analysis, per-app internet usage and hardware/system inventory, with unit tests for every collector.

Both are liquid-glass system monitors, process managers, cleaners, service managers and security guards that go beyond Stacer and Windows Task Manager:

- **Processes:** live CPU/RAM/disk/connection table, search and filters, details (open files,
  sockets, environment, cgroup) and guarded actions (terminate, kill, kill tree, suspend, resume,
  renice, I/O priority, CPU affinity).
- **Hogs:** ranks processes and installed apps by resource pressure with reasons and actions.
- **Hardware & System:** CPU cores/clocks/governors, GPU nodes, display server, memory, storage,
  audio, USB/Bluetooth, cameras, sensors, distro/kernel/desktop, Secure Boot/TPM/LUKS/firewall/
  SELinux posture and on-demand update checks.
- **Battery & Power:** health, capacity, thermals, power profiles, suspend and lock.
- **Network:** interfaces, routes, DNS, throughput graphs, opt-in public IP, live socket table.
- **Apps / Uninstaller:** every package from apt/dpkg, rpm, pacman, flatpak and snap with sizes.
- **Cleaner:** package/user caches, thumbnails, trash, temp files, rotated logs, journal vacuum and
  unused runtimes - safe items pre-checked, review items moved to a restorable trash.
- **Services & Startup:** systemd system/user units with start/stop/restart/enable/disable plus
  autostart entries and cron jobs.
- **Virus Guard:** offline heuristics for temp-path execution, deleted binaries, miner patterns,
  kernel-thread masquerading, hidden processes, risky startup hooks, world-writable PATH entries,
  `ld.so.preload` and more, with kill/quarantine and a posture checklist.
- **Diagnostics & Benchmark:** display/audio/keyboard tests plus CPU, memory and disk scoring.

```bash
cd pc
python3 -m pip install -r requirements.txt
python3 run.py
```

Unit tests (`pytest`), an offscreen UI smoke driver and a screenshot renderer are included in `pc/`.

---

## 🚀 App Architecture

```text
MainActivity + Compose Navigation (Home / Awake / Cleaner / Apps / Tools)
                    |
        +-----------+-----------+-------------------+------------------+
        |                       |                   |                  |
        v                       v                   v                  v
 DashboardScreen         ProcessesScreen       CleanerScreen      ToolsScreen
 Battery/RAM tiles       Hibernation engine    Junk/Large/Photo   Sync/Themes/Home
 Lifetime stats          Whitelist + guard     Schedule worker    Battery/Admin/Security
        |                       |                   |                  |
        +-----------+-----------+-------------------+------------------+
                    |
                    v
 CelTraceViewModel + PreferencesRepository (DataStore)
                    |
        +-----------+-----------+-------------------+
        |                       |                   |
        v                       v                   v
 TelemetryEngine        HibernationCoordinator   StorageCleanerEngine
 ProcessScannerEngine   Accessibility/Shizuku    AutoCleanWorker
 BatteryProfileEngine   Device Admin / ScreenOff CloudSyncRepository (optional Firebase)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Kotlin 2.4.21 |
| **UI** | Jetpack Compose, Material 3, custom Canvas liquid-glass components |
| **State** | ViewModel, Kotlin Coroutines, DataStore Preferences |
| **Background** | WorkManager, foreground services, boot receiver, widgets |
| **System tools** | Shizuku API, Accessibility service, Device Admin, AppWidget provider |
| **Cloud (optional)** | Firebase Auth + Cloud Firestore, Google Credential Manager |
| **Networking** | OkHttp, open-source UAD package index lookup |
| **SDK** | `minSdk 24`, `targetSdk 36`, `compileSdk 36.1` |
| **Build** | Android Gradle Plugin 9.1.1, Gradle 9.3.1, JDK 21 |
| **Package** | `henryjayz.celsuite.trace` (namespace remains `com.example`) |

---

## 🔐 Permissions & Privacy

Cel.Trace uses Android's privileged tools only when you enable the matching feature:

| Permission / tool | Why it is used |
| :--- | :--- |
| **Usage Access** (`PACKAGE_USAGE_STATS`) | Find awake background apps and recently used apps |
| **Accessibility Service** | Tap Force Stop for selected apps when hibernating |
| **Device Admin** | Instant screen lock, anti-uninstall guard, optional camera lock and failed-unlock alerts |
| **All Files Access** (`MANAGE_EXTERNAL_STORAGE`) | Deep junk, large-file and photo-advisor scans |
| **Overlay permission** | Floating progress overlay during cleanup and boost actions |
| **Notifications** | Progress, hibernation and cleanup status |
| **Shizuku / `WRITE_SECURE_SETTINGS`** | Optional battery-saver and secure-settings helpers |
| **Internet** | Optional Google/Firebase sync and HTTPS UAD package-index lookup |

The welcome flow explains the local-only data model before you continue. No passwords, personal media or chat content are uploaded by Cel.Trace.

---

## 🔑 Building & Signing Notes

The private source repository contains the Gradle project, tracked signing artifacts and notes:

- `apk/SIGNING_INFO.txt` documents the build version and debug signing identity.
- `apk/debug-signing.keystore` is the tracked debug signing keystore (also mirrored as `apk/debug-signing.keystore.base64`).
- `apk/CelSuiteTrace-v2612.12.0-debug.apk` and `zip/CelSuiteTrace-v2612.12.0-apk.zip` are the original baseline artifacts from the first source import.
- For new builds, set `KEYSTORE_PATH`, `STORE_PASSWORD` and `KEY_PASSWORD` for the release signing config, or use the debug keystore for local testing.
- Debug signing certificate used by the existing builds:
  - SHA-1: `D6:93:8C:F7:69:07:17:A5:AB:98:D6:20:B0:0A:88:41:D8:99:35:AD`
  - SHA-256: `86:64:EF:5D:2A:6F:0C:2D:B8:E5:E4:C8:E3:65:82:C1:AD:58:95:FF:2B:AF:D7:66:E5:31:E8:EC:AC:59:70:F0`

```bash
# Example local debug build
export ANDROID_HOME=/path/to/android-sdk
export JAVA_HOME=/path/to/jdk21
gradle :app:assembleDebug --console=plain
```

---

## 🧭 Project Lineage

- **Source repository:** [HenryJayZ/CelSuite_Trace_Source-Code](https://github.com/HenryJayZ/CelSuite_Trace_Source-Code)
- **Design identity:** Pastel-pink CelWeave woven wallpaper, Cel Tracer feather + clipboard mark, Liquid Glass cards and pink glow accents
- **Version line:** `v2612.21.1` (Trace Monitor + Virus Guard + Hardware Hogs release)

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for release notes.

---

<div align="center">

<img src="banner_footer.webp" alt="CelSuite Trace Footer" width="100%" style="border-radius: 14px; max-width: 820px;" />

<br>

<sub>Part of the <b>CelSuite</b> ecosystem - programs you didn't know you needed. Built with love by HenryJayz.</sub>

</div>
