<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu Share Icon" width="96" height="96" />

# Zonu Share

**4-mode remote desktop control, 60 FPS screen sharing & encrypted multi-channel file transfer — 100% Freeware.**

[![Version](https://img.shields.io/badge/Version-v1.0.0-059669?style=for-the-badge)](https://github.com/zonu-win/zonu-share/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-share/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-share/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-0284c7?style=for-the-badge)](https://share.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu Share?](#what-is-zonu-share) · [Use Cases](#what-can-you-use-zonu-share-for) · [Downloads](#cross-platform-downloads--availability) · [4 Transport Modes](#4-high-speed-transport-modes) · [Security](#security--privacy) · [FAQ](#frequently-asked-questions) · [Official Website](https://share.zonu.win/)

<br />

<img src=".github/assets/banner.svg" alt="Zonu Share — Cross-Platform Screen Sharing, 4-Mode Remote Desktop Control & File Transfer" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu Share** compiled releases, full documentation, SHA-256 verification checksums, and issue tracking only. **Zonu Share** is **100% Freeware** — free forever for personal and commercial use, with **zero subscriptions, zero nag popups, zero ads, and zero telemetry**. Source code is proprietary and not distributed here.

---

## What Is Zonu Share?

**Zonu Share** is a lightweight, ultra-fast, privacy-first **remote desktop control, screen sharing, and multi-channel file transfer application** built with **Rust** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of paying recurring per-seat remote desktop subscriptions or enduring session timeouts and commercial-use lockouts, Zonu Share delivers native 60 FPS remote access and encrypted file transfer completely free.

Connect across the internet or local Wi-Fi using **4 selectable transport modes** (**WebRTC P2P**, **QUIC / Raw UDP**, **WireGuard Mesh**, and **Direct LAN**), protect every workstation with **Dual Password Authentication** (rotating Temporary Password + **Argon2id** Permanent Password), and manage active sessions cleanly through the collapsible **3-Edge Remote Session HUD** (Top recording/annotation bar, Left live file transfer drawer, Right real-time session chat).

### One Lightweight App Replacing Paid Remote Suites

| If you are looking for a free alternative to… | What Zonu Share gives you instead |
| --- | --- |
| **TeamViewer / AnyDesk** | **\$0 forever** for personal & commercial use — zero session lockouts, zero nag popups, zero cloud accounts, and native **Rust + Tauri v2** speed. |
| **Parsec / RustDesk** | **4 selectable transport modes** (WebRTC P2P, QUIC / Raw UDP `quinn`, WireGuard Mesh, Direct LAN) + **DXGI Desktop Duplication** & **H.264 HW encoding** up to 60 FPS. |
| **WeTransfer / LocalSend** | Built-in **Multi-Channel File Transfer** over Local Wi-Fi (LAN), WireGuard Mesh, or HTTPS Cloudflare Quick Tunnel with QR codes & direct links — zero cloud storage. |

---

## 4 High-Speed Transport Modes

| Priority | Transport Mode | Protocol & Engine | Best For |
| :---: | --- | --- | --- |
| **1** | **WebRTC P2P** | Direct P2P over UDP + STUN/TURN | Instant internet connections through home/office NATs & firewalls |
| **2** | **QUIC / Raw UDP** | Native Rust `quinn` + TLS 1.3 (0-RTT) | Maximum native frame rate & lowest latency remote control |
| **3** | **WireGuard Mesh** | Encrypted UDP Mesh Tunnel auto-detect | Private team VPNs, Tailscale/WireGuard workstations & homelabs |
| **4** | **Direct LAN** | Direct Local TCP / UDP | Gigabit zero-internet local Wi-Fi & Ethernet studio control |

---

## What Can You Use Zonu Share For?

| Real-World Use Case | How Zonu Share Helps |
| --- | --- |
| **Remote IT Support & Helpdesk** | Pair in seconds using a 9-digit Workstation Access ID + Temporary Password. Annotate directly on screen via the **Top HUD**, chat via the **Right HUD**, and push files via the **Left HUD**. |
| **Unattended Workstation Access** | Configure an **Argon2id Permanent Password** and Windows Startup (`--autostart`) so your office or home PC waits silently in the System Tray. |
| **Presentations & Code Reviews** | Turn on **View Only Mode** to lock all remote mouse, keyboard, clipboard, and file actions in Rust while keeping optional **Microphone** audio active. |
| **Multi-Partner Remote Management** | Connect outbound to multiple remote workstations simultaneously while your own workstation enforces strict single-host safety. |
| **Instant PC ↔ Phone File Sharing** | Start the on-demand **LAN File Server** or **Cloudflare Quick Tunnel** with QR codes and direct links — receivers need zero app installation. |

> Read full workflows in [`docs/USE_CASES.md`](./docs/USE_CASES.md) and [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md).

---

## Cross-Platform Downloads & Availability

Download official, unmodified releases from the [Official Website](https://share.zonu.win/download) or [GitHub Releases](https://github.com/zonu-win/zonu-share/releases).

### Supported Platforms

| Platform | Status | Formats | Details |
| --- | :---: | --- | --- |
| **Windows 10/11 (`x64`)** | **Available (`v1.0.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` | Branded NSIS installer (with Desktop/Start Menu/Autostart options), MSI, and standalone Portable binary. |
| **macOS** *(Apple Silicon & Intel)* | **Available (`v1.0.0`)** | Universal `.dmg` | Native Universal macOS desktop package (`aarch64` + `x86_64`). |
| **Linux (`x64`)** | **Available (`v1.0.0`)** | `.deb`, `.rpm`, `.AppImage` | Native packages for Ubuntu, Debian, Fedora, RHEL, Arch & portable AppImage. |
| **Android (`Universal — ARM64 + ARMv7`)** | **Available (`v1.0.0`)** | `.apk` | Native Tauri v2 Universal Android app signed with permanent production release key. |

### Official `v1.0.0` Packages & SHA-256 Checksums

<!-- CHECKSUMS_TABLE_START -->
_Release checksums will be populated upon build completion._
<!-- CHECKSUMS_TABLE_END -->

> Full machine-verifiable checksums manifest: [`SHA256SUMS.txt`](./SHA256SUMS.txt). Verify locally in your browser (0 bytes uploaded) at **[share.zonu.win/download](https://share.zonu.win/download)**.

---

## Security & Privacy

- **Zero Telemetry & Zero Accounts:** No login, no cloud relay logs, and no background analytics.
- **Argon2id + HMAC-SHA256 + CSPRNG:** Local password hashing and token-authenticated pairing handshakes.
- **Rust-Enforced View-Only PermissionGuard:** Blocks all remote input, clipboard, and file access when View Only is enabled (Microphone remains optional).
- **Symlink & CSRF Sandboxed File Transfer:** Canonicalized local paths prevent directory traversal and symlink escapes.
- **Smart System Tray Guard:** Active connections automatically minimize to System Tray on close; idle closes show a 3-option Exit Confirmation dialog.

See full details in [`SECURITY.md`](./SECURITY.md) and [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Frequently Asked Questions

- **Is Zonu Share free for commercial use?** Yes — 100% Freeware forever for personal and commercial use. See [`LICENSE`](./LICENSE).
- **Do I need an account?** No — everything works locally with your 9-digit Access ID and Dual Passwords.
- **More questions?** See [`docs/FAQ.md`](./docs/FAQ.md) or [share.zonu.win/faq](https://share.zonu.win/faq).

---

## Links & Support

- **Official Website:** [https://share.zonu.win/](https://share.zonu.win/)
- **User Guide:** [https://share.zonu.win/guide](https://share.zonu.win/guide)
- **Download & SHA-256 Verifier:** [https://share.zonu.win/download](https://share.zonu.win/download)
- **Support & Security Contact:** `info@zonu.win`
- **Publisher:** Zonu.Win (Zonu Organisation)
