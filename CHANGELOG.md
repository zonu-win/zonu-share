# Changelog

All notable changes to **Zonu Share** are documented in this file.

## [1.0.0] — 2026-12-30

### Added
- **Full-Duplex 4-Mode Remote Desktop Transport Engine (Desktop + Android):**
  - **WebRTC P2P** (`UDP + STUN/TURN`) for instant cross-network remote sessions across Wi-Fi, Ethernet, 4G, and 5G.
  - **QUIC / Raw UDP** (`Rust quinn` + TLS 1.3 0-RTT) with bidirectional live video, input control, chat, clipboard, annotations, and file transfer.
  - **WireGuard Mesh** (`UDP Tunnel` auto-detection & routing) for private encrypted mesh networks.
  - **Direct LAN** (`TLS 1.3 QUIC / UDP`) for zero-overhead gigabit local Wi-Fi and Ethernet remote control.
  - **Strict Single-Mode Lock:** Transport switching is locked whenever any live session or non-WebRTC listener is active.
- **Live Two-Way Audio & Android Native Host Support:** WebView microphone capture, Android 10+ `AudioPlaybackCapture` internal system audio, `MediaProjection` screen streaming, `AccessibilityService` touch/swipe/text/nav control, and `WifiLock` + `WakeLock` foreground keep-alive.
- **Persistent Mandatory Force-Update Gate:** Online version manifest verification (`https://share.zonu.win/version.json`) with offline-persistent lock enforcement when a required security/protocol update is published.
- **Hardware-Accelerated Capture Pipeline:** Windows DXGI Desktop Duplication + Media Foundation H.264 hardware encoding path (up to 60 FPS) with automatic GDI fallback.
- **3-Edge Collapsible Remote Session HUD:**
  - **Top Edge:** Full screen recording controls, instant screenshot capture, live annotation/drawing tools, display switcher, Fit/1:1/Fullscreen viewport modes, and View-Only / Audio / Privacy Screen toggles.
  - **Left Edge:** Live partner file browser and direct drag-and-drop file transfer drawer.
  - **Right Edge:** Real-time encrypted session chat drawer.
- **Dual Password Authentication & PermissionGuard:** Temporary rotating session passwords + Argon2id permanent unattended passwords, plus Rust-enforced View-Only lock (blocks all input/files while keeping Microphone optional).
- **Multi-Channel File Transfer:** Local Wi-Fi (LAN) HTTP server, WireGuard LAN/mesh transfer, and worldwide HTTPS Cloudflare Quick Tunnel sharing with QR codes, direct IP/URL links, and CSRF/symlink sandboxing.
- **Smart System Tray & Exit Guard:** Automatically minimizes to System Tray when any session, listener, LAN server, or tunnel is active; prompts a 3-option Exit Confirmation modal (`Background Process`, `Exit`, `Cancel`) when idle. Supports `--autostart` silent tray startup.
- **Branded Cross-Platform Installers & Packages:**
  - Windows NSIS Setup (`.exe`), MSI (`.msi`), and Portable (`.exe`)
  - macOS Universal (`.dmg` — Apple Silicon + Intel)
  - Linux Debian/Ubuntu (`.deb`), Fedora/RHEL (`.rpm`), and Portable (`.AppImage`)
  - Android Universal (`.apk` — ARM64 + ARMv7, production-signed)
- **Built-in Offline User Guide, Privacy Policy & Terms:** Full in-app documentation matching [share.zonu.win](https://share.zonu.win/).
