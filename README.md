<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu Share Icon" width="96" height="96" />

# Zonu Share

**4-mode remote desktop, 60 FPS hardware-accelerated screen sharing, 3-edge collapsible Remote HUD & raw-binary LAN/Tunnel file transfer — 100% free forever.**

[![Version](https://img.shields.io/badge/Version-v1.0.0-059669?style=for-the-badge)](https://github.com/zonu-win/zonu-share/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-share/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-share/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-0284c7?style=for-the-badge)](https://share.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu Share?](#what-is-zonu-share) · [Use Cases](#what-can-you-use-zonu-share-for) · [Downloads](#cross-platform-downloads--availability) · [Screenshots](#interface--screenshots) · [Why Zonu Share?](#why-zonu-share) · [Architecture](#how-it-works) · [Quick Start](#quick-start-3-steps) · [FAQ](#frequently-asked-questions) · [Discussions](https://github.com/zonu-win/zonu-share/discussions) · [Official Website](https://share.zonu.win/)

<br />

<img src=".github/assets/banner.png" alt="Zonu Share — Remote Desktop, Screen Sharing & File Transfer by Zonu.Win" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu Share** compiled releases, full documentation, SHA-256 verification checksums, and community issue tracking only. **Zonu Share** is **100% Freeware** — free forever for personal, educational, IT support, studio, and commercial use, with **zero ads, zero subscriptions, zero commercial-use lockouts, and zero telemetry**. Source code is closed and not distributed here.

---

## What Is Zonu Share?

**Zonu Share** is a lightweight, privacy-first **cross-platform remote desktop, screen sharing, and bidirectional file transfer suite** engineered with **Rust** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of fighting commercial-use timeouts, bloated 100 MB Electron installers, mandatory cloud accounts, or slow relay-only streams, Zonu Share delivers native **60 FPS hardware-accelerated control** across **4 selectable transport modes** in a compact, zero-telemetry package.

Switch on demand between **WebRTC P2P** (`UDP + STUN/TURN`), **QUIC / Raw UDP** (`Rust quinn · TLS 1.3 · 0-RTT`), **WireGuard Mesh** (`UDP Tunnel`), and **Direct LAN** (`TCP / UDP`) — powered by **Windows DXGI Desktop Duplication + Media Foundation H.264 / GDI**, **Android MediaProjection + AccessibilityService**, and native **Rust + Tauri v2** desktop/mobile builds. Control multiple partner workstations simultaneously from a clean **Multi-Session Tab Strip**, collaborate with the **3-Edge Collapsible Remote HUD** (Top: Screen Recording, Screenshot & Live Annotations; Left: Live File Share Drawer; Right: Real-Time Session Chat), and protect every host with **Dual Passwords (Argon2id)**, **8 engine-enforced Session Permissions**, and the **View Only + Microphone Rule**.

Built natively for **Windows 10/11 (`x64`)**, **macOS Universal (Apple Silicon & Intel)**, **Linux (`x64` — `.deb`, `.rpm`, `.AppImage`)**, and **Android Universal (`ARM64 + ARMv7` `.apk`)**, Zonu Share also includes a hardened **1 MB Chunked Raw-Binary File Transfer** engine with QR code + LAN/Cloudflare Tunnel browser sharing.

### One Lightweight App Replacing Four Paid Tools

| If you are looking for a free alternative to… | What Zonu Share gives you instead |
| --- | --- |
| **TeamViewer / AnyDesk Commercial Plans** | Instant 9-digit Access ID pairing, multi-session remote control, unattended Argon2id Permanent Password, and Saved Devices — **$0 forever with zero commercial lockouts**. |
| **Parsec / Cloud-Relayed Screen Sharing** | **4 selectable high-speed transports** (`WebRTC P2P`, `QUIC / Raw UDP`, `WireGuard Mesh`, `Direct LAN`) paired with **DXGI + H.264 HW 60/120 FPS** capture and **YUV 4:4:4 crisp text** mode. |
| **Screen Recorders & Annotation Tools** | Built-in **Top-Edge Remote HUD** with one-click local recording (`Rec`), instant screenshots (`Shot`), and live pen/arrow/box/text **Screen Annotations** right over the remote session. |
| **Cloud Drives & FTP File Transfers** | **1 MB Chunked Raw-Binary File Transfer** (Partner Folder, Local Shared Folder, 2-Way Split View) plus zero-install **LAN & Cloudflare HTTPS Tunnel** browser links with QR codes. |

---

## What Can You Use Zonu Share For?

| Real-World Use Case | How Zonu Share Helps |
| --- | --- |
| **Remote IT & Client Support**<br /><sub>Zero Install · Zero Timeouts</sub> | Run the standalone **Windows Portable `.exe`** with zero admin setup, connect via 9-digit Access ID + auto-rotated Temporary PIN, annotate buttons on screen, and push fix files through the Left-Edge File Drawer. |
| **Gigabit LAN & WireGuard Control**<br /><sub>Sub-5 ms · 60/120 FPS</sub> | Select **Direct LAN** or **WireGuard Mesh** with **DXGI + H.264 HW** encoding and **YUV 4:4:4** chroma for razor-sharp code editing, video timelines, and homelab administration with zero internet round-trips. |
| **Safe Read-Only Demos & Training**<br /><sub>View Only + Microphone Rule</sub> | Toggle **`View Only`** (or click **`Accept View Only`** on incoming requests) to lock input, clipboard, file transfer, and recording in Rust while keeping **`Microphone`** active for live voice guidance. |
| **Multi-PC Workstation Management**<br /><sub>Multi-Session Tabs + Saved Devices</sub> | Connect outward to multiple partner workstations at once, switch live screens via the **Multi-Session Tab Strip**, organize endpoints in **Saved Devices**, and close safely to the **System Tray**. |
| **High-Speed Bidirectional File Transfer**<br /><sub>1 MB Raw-Binary + Browser Links</sub> | Move multi-gigabyte folders directly over LAN TCP, WireGuard, or Cloudflare HTTPS Tunnel with zero Base64 overhead, CSPRNG tokens, CSRF protection, and symlink sandboxing. |
| **Mobile-to-PC Monitoring**<br /><sub>Production-Signed Android APK</sub> | Install the universal **Android `.apk`** (`ARM64 + ARMv7`) to monitor builds, transfer files, or take full control of your desktop workstation from your phone. |

> Explore step-by-step workflows for every scenario in [`docs/USE_CASES.md`](./docs/USE_CASES.md).

---

## Cross-Platform Downloads & Availability

Choose either official source to download unmodified, SHA-256 verified `v1.0.0` releases:

- **Option 1 — [Official Website Download Portal](https://share.zonu.win/download):** Fast global edge downloads with an interactive local browser SHA-256 verifier (0 bytes uploaded).
- **Option 2 — [GitHub Releases](https://github.com/zonu-win/zonu-share/releases):** Direct release binaries and [`SHA256SUMS.txt`](./SHA256SUMS.txt) hosted on GitHub.

### Supported Platforms

| Platform | Status | Formats | Details |
| --- | :---: | --- | --- |
| **Windows 10/11 (`x64`)** | **Available (`v1.0.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` | Native Rust + Tauri v2 with DXGI + H.264 HW, System Tray & Close Guard. |
| **macOS Universal** *(Apple Silicon & Intel)* | **Available (`v1.0.0`)** | Universal `.dmg` | Native WKWebView + Rust core for M1–M4 and Intel Macs. |
| **Linux (`x64`)** | **Available (`v1.0.0`)** | `.deb`, `.rpm`, `.AppImage` | Native packages for Ubuntu, Debian, Fedora, Arch, Manjaro & more. |
| **Android 10+** *(Universal)* | **Available (`v1.0.0`)** | Universal `.apk` | Production-signed `arm64-v8a` + `armeabi-v7a` universal package. |

### Official `v1.0.0` Packages & SHA-256 Checksums

| Platform & Edition | GitHub Release | Website Mirror | Size | SHA-256 Checksum |
| --- | --- | :---: | --- | --- |
| **Windows Setup (`.exe`)** | [`zonu-share-setup.exe`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share-setup.exe) | [Website](https://share.zonu.win/download) | 3.23 MB<br /><sub>3,391,711 bytes</sub> | `C2AE1E5828D6D72776F1F455CD2B0B372C388D0EFB29D07BD41E37E34B986236` |
| **Windows MSI (`.msi`)** | [`zonu-share.msi`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.msi) | [Website](https://share.zonu.win/download) | 4.40 MB<br /><sub>4,612,096 bytes</sub> | `A67351C5F37F92D71C73DE72850A7231C70AEB4A96AFFAC7DE899D75CDC0C552` |
| **Windows Portable (`.exe`)** | [`zonu-share-portable.exe`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share-portable.exe) | [Website](https://share.zonu.win/download) | 9.14 MB<br /><sub>9,581,056 bytes</sub> | `C5F5065130AC07C8EE7A402C2CE9F20E639F09636287AB05208EB99322E9B87C` |
| **macOS Universal (`.dmg`)** | [`zonu-share.dmg`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.dmg) | [Website](https://share.zonu.win/download) | 8.19 MB<br /><sub>8,583,960 bytes</sub> | `C53697439E17964B1300076DCB96BD0231C35D6FE7A03A8EB8E76FB62065DE66` |
| **Linux Debian / Ubuntu (`.deb`)** | [`zonu-share.deb`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.deb) | [Website](https://share.zonu.win/download) | 4.49 MB<br /><sub>4,704,562 bytes</sub> | `FD8DE9D79C9445F6BD20370B86C0E6D2F27B8C10212CB2C1E42737DB7C3FD437` |
| **Linux Fedora / RHEL (`.rpm`)** | [`zonu-share.rpm`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.rpm) | [Website](https://share.zonu.win/download) | 4.49 MB<br /><sub>4,709,620 bytes</sub> | `2C81AE58D2B37BF576C70192D9D057B1C9B7F9A348E68CBABE06143E6C975C28` |
| **Linux Portable (`.AppImage`)** | [`zonu-share.AppImage`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.AppImage) | [Website](https://share.zonu.win/download) | 79.30 MB<br /><sub>83,147,256 bytes</sub> | `0A9F2DA78C19AFCAD0625CD56DEAFF6087D03D5F0E9B108A026FC8173AE36695` |
| **Android Universal (`.apk`)** | [`zonu-share.apk`](https://github.com/zonu-win/zonu-share/releases/download/v1.0.0/zonu-share.apk) | [Website](https://share.zonu.win/download) | 9.01 MB<br /><sub>9,444,024 bytes</sub> | `8C71B7D98261D4817F0F79E3266914F0313B5FACA9F82064979B6886928EFDD8` |

<details>
<summary><b>Verify Binary Integrity (Windows, macOS &amp; Linux SHA-256 Check)</b></summary>

<br />

Compare the output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) or [`https://share.zonu.win/version.json`](https://share.zonu.win/version.json):

```powershell
# Windows (PowerShell)
Get-FileHash .\zonu-share-setup.exe -Algorithm SHA256
Get-FileHash .\zonu-share.msi -Algorithm SHA256
Get-FileHash .\zonu-share-portable.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 zonu-share.dmg

# Linux
sha256sum zonu-share.deb zonu-share.rpm zonu-share.AppImage zonu-share.apk
```

</details>

---

## Interface & Screenshots

Explore the real **Zonu Share v1.0.0** interface — click any image to zoom, or open the [full 12-screen visual walkthrough (`docs/SCREENSHOTS.md`)](./docs/SCREENSHOTS.md).

### Connect & Share — Light & Dark Mode

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/01-connect-and-share-light.png" alt="Connect & Share — Light Mode" /><br />
      <sub><b>Light Mode</b> — 4-Mode Transport Selector (<code>WebRTC P2P</code>, <code>QUIC / Raw UDP</code>, <code>WireGuard Mesh</code>, <code>Direct LAN</code>), 9-digit Access ID, Dual Passwords, 8 Session Permissions, and Live Connection Pipeline.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/02-connect-and-share-dark.png" alt="Connect & Share — Dark Mode & Compact Sidebar" /><br />
      <sub><b>Dark Mode &amp; Compact Sidebar</b> — High-contrast low-glare theme with collapsible icon-only navigation rail, instant QR pairing, and real-time hardware codec telemetry.</sub>
    </td>
  </tr>
</table>

### 3-Edge Collapsible Remote HUD & Incoming Approval Guard

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/03-remote-hud-3-edge-session.jpg" alt="Active Remote Desktop Session — 3-Edge Collapsible HUD" /><br />
      <sub><b>3-Edge Collapsible Remote HUD</b> — Full-viewport remote session with Multi-Session tabs, Top Edge Recording/Screenshot/Annotation bar, Left Edge Live File Share drawer, and Right Edge Real-Time Chat.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/04-incoming-connection-request.png" alt="Incoming Connection Request & Permission Guard" /><br />
      <sub><b>Incoming Connection Request</b> — Explicit caller ID verification with pre-accept toggles for all 8 permissions plus one-click <code>Decline</code>, <code>Accept View Only</code>, and <code>Accept Session</code>.</sub>
    </td>
  </tr>
</table>

### Bidirectional File Transfer & Dual-Password Security Vault

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/05-file-transfer-bidirectional.png" alt="High-Speed Bidirectional File Transfer" /><br />
      <sub><b>High-Speed Bidirectional File Transfer</b> — 1 MB chunked raw-binary streaming across <code>Partner Folder</code>, <code>My Shared Folder</code>, <code>Both Sides (Split)</code>, and <code>Tunnel &amp; Wi-Fi Link</code> with zero Base64 overhead.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/07-security-and-access-vault.png" alt="Security & Access — Dual Password Vault" /><br />
      <sub><b>Security &amp; Access Vault</b> — Auto-rotated Temporary PIN, Argon2id-hashed Permanent Unattended Password, Brute-Force Lockout (5 tries), 2FA TOTP policy, and Access Control Lists.</sub>
    </td>
  </tr>
</table>

### Explore All 12 Screens

<details>
<summary><b>Saved Devices &amp; Session History Audit Log (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/06-saved-devices-address-book.png" alt="Saved Devices & Trusted Workstations" /><br />
      <sub><b>Saved Devices</b> — Organize trusted workstations across <code>Online Now</code>, <code>Favorites</code>, <code>Workstations</code>, <code>Personal PCs</code>, <code>Mobile Units</code>, and <code>Servers &amp; Nodes</code> for one-click reconnect.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/08-session-history-audit-log.png" alt="Session History & Auditable Connection Log" /><br />
      <sub><b>Session History</b> — Local auditable log tracking Recorded Sessions, Average Frame Rate, Median RTT Latency, direction/mode filters, and one-click <code>Export CSV</code>.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Engine Settings (Hardware Codec) &amp; Network / Edge Relays (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/09-engine-settings-hardware-codec.png" alt="Engine Settings — Hardware GPU Encoding" /><br />
      <sub><b>Engine Settings</b> — Configure <code>30 / 60 / 120 FPS</code> caps, <code>YUV 4:2:0</code> / <code>YUV 4:4:4 (Crisp Text)</code>, Windows DXGI / Media Foundation GPU acceleration &amp; platform codec profiles, and Adaptive Bitrate Scaling.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/10-network-and-relays.png" alt="Network & Relays — NAT Traversal & LAN Discovery" /><br />
      <sub><b>Network &amp; Relays</b> — Dual-Stack IPv4/IPv6 diagnostics, latency probing across global fallback relays, Self-Hosted Server config, and LAN Direct Signaling with HMAC-SHA256 Handshake verification.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Offline User Guide &amp; About / Runtime Specs (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/11-offline-user-guide.png" alt="Built-In Offline User Guide" /><br />
      <sub><b>Offline User Guide</b> — Searchable step-by-step documentation for every transport mode, HUD control, security guard, and shortcut — works 100% offline.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/12-about-and-runtime-specs.png" alt="About & Runtime Specifications" /><br />
      <sub><b>About &amp; Updates</b> — Offline Privacy Policy, Terms, 100% Freeware License, live Security Fingerprint, <code>Export Info (.txt)</code>, <code>Diagnostics (.json)</code>, and changelog.</sub>
    </td>
  </tr>
</table>

</details>

<p align="center"><a href="./docs/SCREENSHOTS.md"><b>View Full 12-Screen Walkthrough &amp; Option Descriptions →</b></a></p>

---

## Why Zonu Share?

| Capability | **Zonu Share** | Commercial Remote Apps | Generic VNC / RDP |
| --- | :---: | :---: | :---: |
| **Pricing & Commercial Use** | **$0 Forever (100% Freeware)** | Paid seats / 5-min lockouts | Free (complex setup) |
| **Account / Cloud Sign-In** | **None Required** | Mandatory accounts | None |
| **4 Selectable Transports** | **WebRTC · QUIC · WireGuard · LAN** | Proprietary relay only | Single protocol |
| **Native Capture & Input** | **Win DXGI+SendInput · Android MediaProjection+Accessibility** | Tier-gated | Limited / CPU-heavy |
| **3-Edge Collapsible Remote HUD** | **Top Rec/Annotate · Left Files · Right Chat** | Cluttered floating bars | None |
| **View Only + Microphone Rule** | **Engine-Enforced Rust `PermissionGuard`** | Manual policy menus | None |
| **Raw-Binary File Transfer + QR Link** | **1 MB Chunked + LAN/Tunnel Browser Link** | Paid add-on / size caps | Separate FTP/SMB |
| **Zero Telemetry & Zero Ads** | **Strictly Zero** | Telemetry & upgrade nags | Varies |

---

## Complete Feature Overview (All 9 Modules)

| Module | What It Does |
| --- | --- |
| **1. Connect & Share** | 4-mode on-demand transport selector (**WebRTC P2P**, **QUIC / Raw UDP**, **WireGuard Mesh**, **Direct LAN**) with exclusive host-mode lock, 9-digit Zonu Access ID, Dual Password authentication, 8 real-time Session Permissions, and multi-session partner connection pipeline. |
| **2. 3-Edge Collapsible Remote HUD** | Full-screen multi-session remote viewer with **Top Edge** (Recording, Screenshot, Pen/Arrow/Shape/Text Annotations), **Left Edge** (Live File Share drag-and-drop drawer), **Right Edge** (Real-Time Session Chat), display switcher, and `F11` / `Ctrl+Shift+F` fullscreen controls. |
| **3. Saved Devices** | Categorized trusted workstation address book (`Online Now`, `Favorites`, `Workstations`, `Personal PCs`, `Mobile Units`, `Servers & Nodes`) with instant search, friendly aliases, and one-click unattended reconnect. |
| **4. Bidirectional File Transfer** | **1 MB chunked raw-binary stream** with zero Base64 overhead across `Partner Folder`, `My Shared Folder`, `Both Sides (Split)`, `Live Stream Queue`, and `Tunnel & Wi-Fi Link` (QR code + LAN IP / Cloudflare HTTPS browser sharing). |
| **5. Security & Access** | Auto-rotated Temporary PIN, local **Argon2id** Permanent Password vault, brute-force lockout (5 attempts), 2FA TOTP preference, cryptographic `SHA256` device fingerprint, and Access Control Lists (ACL). |
| **6. Session History** | Local auditable connection log with Average FPS, Median RTT Latency, direction/mode filters, and one-click **CSV Export**. |
| **7. Engine Settings** | **30 / 60 / 120 FPS** target caps, **YUV 4:2:0 / 4:4:4 (Crisp Text)**, Windows DXGI + Media Foundation GPU acceleration & platform codec profiles, Adaptive Bitrate Scaling, Opus audio, and silent System Tray startup. |
| **8. Network & Relays** | Dual-Stack IPv4/IPv6 NAT diagnostics, Global Edge Relay latency probing, Self-Hosted Server & Proxy settings, and zero-server **LAN Direct Signaling + HMAC-SHA256 Handshake** verification. |
| **9. Offline Guide & About** | Bundled searchable **User Guide**, **Privacy Policy**, **Terms & Conditions**, **100% Freeware License**, live runtime specs, and one-click `.txt`/`.json` diagnostic exports. |

---

## How It Works

```mermaid
flowchart LR
  subgraph HOST["Host Workstation (Zonu Share v1.0.0)"]
    DX["DXGI + H.264 HW\n60/120 FPS Capture"]
    PG["Rust PermissionGuard\n(8 Toggles + View-Only Mic Rule)"]
    VAULT["Argon2id Vault\n+ HMAC-SHA256 Auth"]
    FS["1 MB Raw-Binary\nFile Engine + Sandbox"]
  end

  subgraph TRANS["4-Mode Transport Layer"]
    T1["WebRTC P2P\nDTLS-SRTP"]
    T2["QUIC / Raw UDP\nRust quinn · TLS 1.3"]
    T3["WireGuard Mesh\nUDP Tunnel"]
    T4["Direct LAN\nZero-Server TCP/UDP"]
  end

  CTRL["Controller Device\n(Windows · macOS · Linux · Android)"]

  DX --> TRANS
  PG --> TRANS
  VAULT --> TRANS
  FS --> TRANS
  TRANS <--> CTRL
```

> Deep dive into the 25-module Rust engine, transport modes, and security hardening in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Quick Start (3 Steps)

### Share Your Screen (Host)
1. Open **Zonu Share** → **Connect & Share** and pick your preferred transport (**WebRTC P2P** is ready immediately; click **Start** for **QUIC**, **WireGuard**, or **Direct LAN**).
2. Click **Copy ID** or **Copy Invite** and share your **9-digit Access ID** and **Temporary Password** (or set an unattended **Permanent Password**).
3. Review the caller ID in the **Incoming Connection Request** modal, adjust permissions if needed, and click **Accept Session** or **Accept View Only**.

### Control a Partner Workstation (Controller)
1. Enter your partner's **9-digit Zonu Access ID** under **Connect to Remote Device** and select **Full Control**, **View Only**, or **File Sync**.
2. Click **Connect to Device**, enter the partner's password, and optionally give the workstation a friendly name to save in **Saved Devices**.
3. Use the **Top / Left / Right Edge Arrows** inside the Remote HUD for recording, annotations, live file transfer, and chat.

---

## System Requirements & Technical Specs

| Specification | Details |
| --- | --- |
| **Supported Platforms** | Windows 10/11 `x64`, macOS Universal (`Apple Silicon + Intel`), Linux `x64`, Android 10+ Universal (`ARM64 + ARMv7`) |
| **Core Engine** | Rust (Tokio + Quinn + Tauri v2 · 25 native modules) + React 19 + TypeScript + Tailwind CSS 4 |
| **Screen Capture & Input** | Windows: DXGI Desktop Duplication + Win32 GDI + `SendInput` · Android: `MediaProjection` + `AccessibilityService` + `AudioPlaybackCapture` · macOS/Linux: Native Rust + Tauri v2 controller, file transfer & WebRTC capture (OS-native ScreenCaptureKit/PipeWire host input is separate from Windows Win32) |
| **Transport Modes** | 1. WebRTC P2P (`DTLS-SRTP`) · 2. QUIC / Raw UDP (`TLS 1.3 · 0-RTT`) · 3. WireGuard Mesh (`UDP`) · 4. Direct LAN (`TCP/UDP`) |
| **Authentication & Security** | Argon2id local vault, HMAC-SHA256 LAN challenge-response, CSPRNG session tokens, CSRF guards, symlink sandbox, brute-force lockout |
| **Tray & Close Protection** | Active sessions auto-minimize to System Tray on close; idle close shows 3-way Exit Dialog (`Background Process`, `Exit`, `Cancel`) |
| **App Telemetry / Cloud** | None (`0 bytes` uploaded · `0` in-app analytics SDKs; the showcase website `share.zonu.win` discloses GTM & Cloudflare Web Analytics separately in its Privacy Policy) |
| **License & Publisher** | 100% Freeware — Published by **Zonu.Win (Zonu Organisation)** |

---

## Frequently Asked Questions

<details>
<summary><b>Is Zonu Share free? Is it open source?</b></summary>

Yes, **100% Freeware** — free forever for personal, educational, IT support, and commercial use with zero ads or subscriptions. The application is **closed-source**; this repository publishes official compiled releases, documentation, checksums, and issue tracking only.

</details>

<details>
<summary><b>Do I need an account or cloud subscription?</b></summary>

No. Zonu Share generates a permanent 9-digit Access ID and cryptographic fingerprint locally on your machine with zero sign-up required.

</details>

<details>
<summary><b>What does View Only mode block?</b></summary>

Enabling **`View Only`** locks Input Control, Clipboard, File Transfer, Privacy Screen, and Screen Recording at the Rust engine level while keeping **`Microphone`** enabled so you can speak live during walkthroughs.

</details>

<details>
<summary><b>Can I connect to multiple partner computers at once?</b></summary>

Yes. You can connect outward to multiple partner Access IDs simultaneously and switch between live streams via the **Multi-Session Tab Strip** inside the Remote HUD.

</details>

<details>
<summary><b>What happens if I close the window during an active session?</b></summary>

If a remote session or file share is running, closing the window automatically hides Zonu Share to the **System Tray** so your connection never drops. If idle, a 3-way **Exit Dialog** lets you choose **Background Process**, **Exit**, or **Cancel**.

</details>

<details>
<summary><b>Where can I report a bug or security vulnerability?</b></summary>

Open a GitHub Issue for bugs or feature requests. For security vulnerabilities, please email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](./SECURITY.md)).

</details>

Read all 12 detailed Q&As in [`docs/FAQ.md`](./docs/FAQ.md).

---

## Documentation Hub

| Document | Description |
| --- | --- |
| [`docs/USE_CASES.md`](./docs/USE_CASES.md) | Step-by-step real-world workflows (IT support, 60 FPS LAN/WireGuard, View-Only training, multi-PC admin, raw-binary transfers) |
| [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md) | Complete 9-module reference & button-by-button guide |
| [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md) | Full 12-screen visual walkthrough & option descriptions |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | 25-module Rust engine, 4-mode transport, DXGI hardware codec & security hardening |
| [`docs/FAQ.md`](./docs/FAQ.md) | 12 detailed answers on features, View-Only rules, licensing, safety & SHA-256 verification |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history and `v1.0.0` highlights |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting & SHA-256 verification policy |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Official cryptographic checksums for all Windows, macOS, Linux & Android `v1.0.0` binaries |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Bug reporting, feature requests & community guidelines |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Community standards (Contributor Covenant v2.1) |
| [`LICENSE`](./LICENSE) | 100% Freeware End-User License Agreement (EULA) |

---

<div align="center">

**Published by [Zonu.Win](https://share.zonu.win/) (Zonu Organisation)**  
Support & Security: [info@zonu.win](mailto:info@zonu.win) · Official Web Guide: [https://share.zonu.win/guide](https://share.zonu.win/guide)

<sub>© 2026 Zonu.Win (Zonu Organisation). All rights reserved.</sub>

</div>
