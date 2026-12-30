# Changelog

## v1.1.0 — 2026-12-30

- **True built-in display disconnect on lid close**: Promotes the `2560×1440` HiDPI virtual display as session primary and disconnects the built-in display via session-scoped display configuration (`kCGConfigureForSession`), eliminating residual backlight glow (`0 Nits` / `DisplayDetachment`) and preventing burn-in during unattended closed-lid operation.
- **Crash-safe automatic recovery**: Re-enables the built-in display *before* destroying the virtual display on lid open, toggle off, quit, or `SIGTERM`/`SIGINT`; persists a lightweight recovery marker for automatic restoration on next launch after an unexpected crash.
- **Honest status reporting**: Menu bar status distinguishes between hardware-disconnected, pending, and failed disconnect states.
- Signed with Apple Developer ID (timestamped) and notarized by Apple (`44fca6b5-1d29-464c-a5d8-20608958dad6`).
- Size: `0.22 MB` (`227,740 bytes`).
- SHA-256: `82b685ab2117817eb91f5767765a378b23dbb461a1fe79eb1b54708cdc0d6804`

## v1.0.0 — 2026-12-28

- Initial public release for macOS 13.0+ (Apple Silicon, arm64).
- Signed with Apple Developer ID and notarized by Apple (`9e3dc3f3-af96-4727-9833-ac6b9098938c`).
- Physical built-in screen off on lid close with automatic 2560×1440 HiDPI virtual display mounting.
- Low-battery auto-sleep guard (10% / 15% / 20% / 30%) with 3% hysteresis to prevent flapping.
- Zero-CLI native Touch ID / Administrator password authorization for background power helper management.
- Clean single-writer privilege separation and strict config file validation.
- SHA-256: `cbbbfff075c8014cacdb3e8aace4a8bd41a584156f52fa6aa299ee69cf063776`
