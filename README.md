<p align="center">
  <img src="res/batteryhub.png" width="108" alt="TrayHub Logo">
</p>

<h1 align="center">TrayHub</h1>

<p align="center">
  <strong>Native Rust Windows Taskbar Monitor for Wireless Peripherals &amp; PC Hardware Telemetry</strong><br>
  Track wireless mice, headsets, earbuds, keyboards, controllers, CPU, GPU, RAM, disks, and network<br>
  directly on your Windows taskbar and in a distraction-free Win32 GDI desktop dashboard.
</p>

<p align="center">
  <a href="https://github.com/fth2745/TrayHub/releases/latest"><img src="https://img.shields.io/badge/release-v1.0.0-7FA8D6?style=flat-square&logo=github" alt="Latest Release"></a>
  <img src="https://img.shields.io/badge/language-Rust-dea584?style=flat-square&logo=rust" alt="Written in Rust">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/renderer-Win32%20GDI%20%2B%20DWM-1B2028?style=flat-square" alt="Win32 GDI + DWM">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square" alt="GPL-3.0">
</p>

---

## Overview

**TrayHub** is a lightweight, zero-framework Windows desktop utility written in Rust. Instead of bundling Electron or WebView2, it renders directly via a custom Win32 GDI + CPU pixel-buffer engine, keeping idle CPU usage near zero while delivering fluid spring physics, crisp ClearType typography, and real-time taskbar widgets.

It unifies **wireless peripheral battery & device configuration** with **live PC hardware telemetry**, **taskbar layout management**, and **input hardware diagnostics** in a single cohesive shell.

---

## Key Features

### 1. Wireless Peripheral Battery & Device Control
- **Live Taskbar Widgets:** Real-time battery percentages, rings, bars, stacked indicators, or icon-only modes right on the Windows 10/11 taskbar (plus multi-monitor mirroring and detachable floating widgets).
- **Real-Data Battery Analytics:** 24-hour, 3-day, 7-day, and 30-day charge/discharge charts that render actual gaps for disconnected periods without fabricating curves, alongside estimated remaining time, average battery life, and charge/discharge rates.
- **Per-Device Configuration:** Configure DPI stages, polling rates, lift-off distance, auto-sleep timers, low-battery warning thresholds, custom device names/icons, and headset ANC/transparency modes on supported hardware.
- **Context-Locked Navigation:** Fixed `224x78px` horizontal momentum-scrollable device strip with a 2px accent Context Lock bar connecting the selected device to its `Battery | History | Configure | Device Settings` tabs.

### 2. Built-in PC Hardware Telemetry (`Hardware`)
- **Sensors:** Live CPU total/core load, CPU temperature, RAM usage, GPU load/VRAM/temperature, disk temperatures/health, and network upload/download throughput with Min / Max / Avg tracking and instant search filtering.
- **Processes & Disks:** Background-sampled (`ProcWorker`) top CPU & RAM consumers with protected-process safeguards (`terminate_verified`), plus NVMe/SATA S.M.A.R.T. health & temperature monitoring.
- **Session Recording & CSV Export:** Record hardware sessions with min/avg/max summaries and export telemetry directly to CSV.
- **Hardware Alerts:** Configurable threshold, duration, and cooldown rules for CPU temperature, GPU temperature, disk temperature, and SSD health, with optional audio alerts and fullscreen mute.
- **Taskbar Sensor Readability Modes (`SensorStyle`):** Choose between icon-only, split icons with labels, inline labels, or two-row compact readouts.

### 3. Unified Taskbar Studio (`My Taskbar`)
- **Live Zoomable Preview:** Inspect your actual Windows taskbar and floating widgets in `Taskbar close` or `Full desktop` view with `Ctrl + Scroll` zoom (`1x–8x`) and drag-to-pan.
- **Three-Tab Studio:** Manage `Layout & Widgets` (per-monitor visibility, ordering, presets), `Indicator Style`, and `Position & Behaviour` in one place.

### 4. Input Hardware Diagnostics (`Tests`)
- **Keyboard Tester:** Full-layout key matrix with chatter/bounce and repeat-interval suspect detection.
- **Mouse Tester:** Real-time polling rate measurement and 2D raw-input sensor path tracing.
- **Gamepad Tester:** XInput stick drift, deadzone, trigger, and vibration testing.

### 5. Design System & Motion Physics
- **28 Curated Palettes:** 14 dark and 14 light themes with 3-tier surface contrast (`Canvas -> Surface -> Elevated`) and `1px` hairline dividers.
- **Fluid CPU-Rendered Primitives:**
  - **Ink Switch:** Direct-manipulation toggle switches with radial ink-bleed fill and pointer-capture drag.
  - **Tide Progress (`Ring` | `Tide`):** Optional dual-wave liquid battery gauge with slosh impulse physics and dual-layer contrast-masked numerals.
  - **Zero Idle Timer Overhead:** Animation timers automatically stop when springs settle or the window is minimized.
- **23 Built-in Languages** & **JSON CLI (`trayhub-json.exe`)** for scripting and external integrations.

---

## Download & Installation

Download the latest binaries from [**Releases**](https://github.com/fth2745/TrayHub/releases/latest):

| File | Description |
| :--- | :--- |
| `TrayHub-Setup-v1.0.0.exe` | Windows x64 installer (per-user install, no administrator privileges required, automatic settings migration) |
| `trayhub-taskbar.exe` | Portable main taskbar & dashboard executable |
| `trayhub-json.exe` | Headless CLI tool outputting all device statuses as JSON to `stdout` |
| `BatteryHub-Components-Addon-x64.dll` | Hardware telemetry & sensor companion library |
| `SHA256SUMS.txt` | SHA-256 verification checksums |

> [!TIP]
> For maximum text sharpness on high-DPI displays, verify **Settings → Appearance → App scale** is set to **100%** (or your preferred native step) and pick `Segoe UI Variable` or your preferred system font.

---

## Building from Source (Windows x64)

### Prerequisites
- Windows 10 or Windows 11
- Rust MSVC toolchain (`x86_64-pc-windows-msvc`)

### Build Steps

```powershell
# 1. Build the official add-ons and export their SHA-256 hashes
cargo build --release --manifest-path addons\components\Cargo.toml
cargo build --release --manifest-path addons\music\Cargo.toml
cargo build --release --manifest-path addons\microphone\Cargo.toml

$env:BH_ADDON_SHA_COMPONENTS = (Get-FileHash "addons\components\target\release\batteryhub_addon_components.dll" -Algorithm SHA256).Hash.ToLower()
$env:BH_ADDON_SHA_MUSIC      = (Get-FileHash "addons\music\target\release\batteryhub_addon_music.dll" -Algorithm SHA256).Hash.ToLower()
$env:BH_ADDON_SHA_MICROPHONE = (Get-FileHash "addons\microphone\target\release\batteryhub_addon_microphone.dll" -Algorithm SHA256).Hash.ToLower()
$env:BH_BUILTIN_HW_DLL       = (Resolve-Path "addons\components\target\release\batteryhub_addon_components.dll").Path

# 2. Build TrayHub binaries
cargo build --release --locked --bins

# 3. Build the Windows Setup installer
$env:BH_PAYLOAD_DIR = (Join-Path $PWD "target\release")
cargo build --release --manifest-path installer\Cargo.toml
```

---

## Credits & License

**TrayHub** is licensed under the **GNU General Public License v3.0 or later (`GPL-3.0-or-later`)**.

### Upstream Attribution
- **BatteryHub:** TrayHub is built upon and rebranded from [BatteryHub (Wireless Device Battery Monitor)](https://github.com/ferloom/Wireless-Device-Battery-Monitor) by `ferloom`, originally inspired by [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor). All upstream wireless device protocols, history engine, and GPL-3.0 licensing are gratefully acknowledged and preserved.
- **TrayHardwareMonitor:** Hardware telemetry, sensor polling, process inspection, and system-tray sensor integration were adapted from **TrayHardwareMonitor**.
