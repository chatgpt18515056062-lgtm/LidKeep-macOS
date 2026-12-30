<div align="center">

<img src="./assets/icon.png" width="88" height="88" alt="LidKeep icon" />

# LidKeep

**Close your MacBook lid. Stay online remotely.**

A lightweight native macOS menu bar utility that physically turns off the built-in display on lid close, mounts a HiDPI virtual monitor for remote access, and automatically sleeps before your battery drains.

[![Release](https://img.shields.io/github/v/release/chatgpt18515056062-lgtm/LidKeep-macOS?style=flat-square&color=007aff)](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-13.0%2B%20Apple%20Silicon-111317?style=flat-square)](https://www.miraclemoment.online/lidkeep/)
[![Notarized](https://img.shields.io/badge/Apple-Notarized-34c759?style=flat-square)](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest)
[![Price](https://img.shields.io/badge/Price-Freeware-007aff?style=flat-square)](https://www.miraclemoment.online/lidkeep/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-6e6e73?style=flat-square)](./LICENSE)

[English](./README.md) · [简体中文](./README.zh-CN.md) · [Website](https://www.miraclemoment.online/lidkeep/) · [Download v1.1.0 DMG](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest)

</div>

---

![LidKeep Live Menu Bar](./assets/slide-01-hero.png)

## Why LidKeep?

Running a MacBook closed for remote desktop, SSH, or long-running AI agent jobs usually forces ugly trade-offs: half-open lids wearing out the panel, terminal `pmset` hacks, or forgetting to restore sleep before tossing your Mac into a backpack.

**LidKeep** lives quietly in your macOS menu bar (just **0.22 MB**) and solves it cleanly:

- **True Built-in Display Disconnect + HiDPI Virtual Display** — Promotes a crisp **2560×1440 HiDPI** virtual monitor to primary and disconnects the built-in display via a session-scoped transaction (`kCGConfigureForSession`) on lid close (0 Nits, zero burn-in), with automatic crash-safe recovery on lid open or exit.
- **10% Battery Safety Guard + 3% Hysteresis** — Keep working unplugged above your threshold; drop below 10% (configurable: `10% / 15% / 20% / 30%`) and LidKeep unmounts the virtual monitor and restores native sleep until recharged to `≥13%` or AC returns.
- **Zero CLI Setup (Touch ID Once)** — Install, upgrade, or uninstall the background power helper directly from the menu bar using native macOS authentication dialogs. Daily toggles require zero prompts.
- **One Switch Back to Native Sleep** — Flip the toggle off before packing your laptop. Every sleep assertion and virtual display releases instantly to prevent bag overheating.

---

## Interface Gallery

| Zero-CLI Touch ID Setup | Low-Battery Safety Guard |
| :---: | :---: |
| ![Touch ID Setup](./assets/slide-02-auth.png) | ![Battery Guard](./assets/slide-03-lowbat.png) |

![Spotlight & Safe Default](./assets/slide-04-default.png)

---

## Download & Verify

| Field | Value |
| :--- | :--- |
| **Latest Version** | `v1.1.0` |
| **Download (GitHub Releases)** | [LidKeep-1.1.0-arm64.dmg](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/releases/latest) |
| **Download (Fast Mirror)** | [dl.miraclemoment.online](https://dl.miraclemoment.online/macos/lidkeep/LidKeep-1.1.0-arm64.dmg) |
| **File Size** | `0.22 MB` (`227,740 bytes`) |
| **Compatibility** | macOS 13.0+ · Apple Silicon (`arm64`) |
| **Apple Notarization** | Accepted (`44fca6b5-1d29-464c-a5d8-20608958dad6`) |
| **SHA-256** | `82b685ab2117817eb91f5767765a378b23dbb461a1fe79eb1b54708cdc0d6804` |

Verify the downloaded DMG locally:

```bash
shasum -a 256 LidKeep-1.1.0-arm64.dmg
spctl -a -vv /Applications/LidKeep.app
```

---

## Quick Start

1. Download **LidKeep-1.1.0-arm64.dmg**, open it, and drag **LidKeep.app** into **Applications**.
2. Click the monitor icon in your menu bar and approve once using **Touch ID** or your administrator password.
3. Close the lid anytime while enabled — toggle it off before packing your MacBook in a backpack.

---

## Privacy & Security Architecture

- **100% local, zero telemetry**: No accounts, no analytics, no outbound tracking.
- **Privilege separation**: Menu bar UI and root power helper operate under strict single-writer isolation.
- **Hardened execution**: Direct `posix_spawn(/usr/bin/pmset)` with zero shell interpolation.
- **Strict config validation**: `O_NOFOLLOW` + `S_ISREG` + 4 KB size limit on helper config reads.
- **Safe shutdown**: Cleanly restores `disablesleep 0` when disabled or quit.

---

## Repository Notice & License

LidKeep is **free, closed-source software** (`All Rights Reserved`). This public repository exists for official binary releases, documentation, changelogs, and community issue tracking. See [LICENSE](./LICENSE).

If LidKeep saves your MacBook or improves your remote workflow, consider giving this repo a ⭐ **Star** and reporting ideas via [Issues](https://github.com/chatgpt18515056062-lgtm/LidKeep-macOS/issues)!
