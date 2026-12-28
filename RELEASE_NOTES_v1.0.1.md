# Rift v1.0.1 (Windows x64)

Stability, UI polish, and security hardening update for **Rift** on Windows 10 and Windows 11 (x64).

## What's New & Fixed

- **Native Maximized Window & Auto-Hide Taskbar:** Replaced exclusive fullscreen startup with native maximized mode so the Windows taskbar (including auto-hide taskbar) works on mouse hover; `F11` toggles true fullscreen. Eliminated the 1px white bottom sliver on Windows 11 via Win32 non-client painting (`SetWindowSubclass`).
- **Pure TUN Health & Live Telemetry:** Fixed false *"Tunnel not responding"* alerts in standalone `TUN` mode, added live traffic/connection counters and watchdog monitoring for pure `TUN`, and hardened `--tun-worker` crash detection in `RiftTunService`.
- **Conflicting Proxy Client Detection:** Added a dismissible Home warning banner when competing proxy clients (Clash Verge, Mihomo, v2rayN, Hiddify, NekoBox, sing-box, etc.) or competing local proxy ports are active.
- **Autostart, Silent Start & Single-Instance Focus:** Wired **Launch with Windows** directly to Windows autostart (`--minimized`), fixed shortcut activation bringing Rift out of the tray / LightWeight Mode, and prevented duplicate `onOpen` runs on window recreate.
- **UI & Installer Polish:** Migrated the Home crystal button to a 4×-supersampled HiDPI `<canvas>` for crisp edges at any DPI/zoom, added silent update notifications with a Home banner, converted the 12-service check to an async streaming worker pool, refined `Dark`/`Midnight`/`Light`/`Pastel` themes, and updated the NSIS installer with 7 languages and dark Liquid Glass artwork while preserving `RiftTunService` on upgrade.
- **Security Hardening:** Added explicit confirmation before executing external `rift://` deep links, protected unrecovered `sysproxy-backup.json` snapshots from accidental deletion, stripped `LANAuthPass` from backups, and masked HWID in diagnostic reports.

## Choosing a Build

- **`Rift_1.0.1_x64-setup.exe`** — Recommended installer (`Program Files`). Supports all modes including `TUN` and `Both`, and preserves `RiftTunService` on upgrade.
- **`Rift_1.0.1_x64-portable.zip`** — Portable archive without installation (System Proxy mode; `RiftTunService` requires installation in `Program Files`).

## Checksums (SHA-256)

```text
9f1bdc9d8d082374c1f502b0b908b2ffed5fbb9ba31344955e7c105d0227d77f  Rift_1.0.1_x64-setup.exe
0387ea06dcca9d59a43ba5cb1b6ad81e8ea9f7bec8275d424e9d9cd4dff8cd73  Rift_1.0.1_x64-portable.zip
```
