# Zonu Share Architecture & Security Design

A technical overview of how **Zonu Share v1.0.0** delivers 60 FPS remote desktop control, 4-mode P2P/mesh/LAN networking, raw-binary file transfer, and strict host-side permission enforcement using a **Rust + Tauri v2** core.

---

## High-Level System Architecture

```mermaid
flowchart TB
  subgraph UI["Frontend Shell (React 19 + TypeScript + Tailwind CSS 4)"]
    CS["Connect & Share\n4-Mode Transport + Live Pipeline"]
    HUD["3-Edge Collapsible Remote HUD\nTop: Rec/Shot/Annotate | Left: Files | Right: Chat"]
    FT["Bidirectional File Transfer\nPartner / Local / Split / Tunnel & Wi-Fi"]
    SEC["Security & Access\nDual Password + Argon2id + ACL"]
  end

  subgraph CORE["Native Rust Engine (Tauri v2 · 25 Modules · Zero Telemetry)"]
    CAP["OS Capture & Input\nWin: DXGI/GDI+SendInput · Android: MediaProjection+Accessibility"]
    INP["OS Input Injection\nMouse / Keyboard / Clipboard / Multi-Monitor"]
    PERM["PermissionGuard\n8 Live Toggles + View-Only Mic Rule"]
    AUTH["Auth & Crypto Vault\nArgon2id + HMAC-SHA256 + CSPRNG Tokens"]
    XFER["Raw-Binary File Engine\n1 MB Chunked TCP + Symlink Sandbox + CSRF"]
  end

  subgraph NET["4-Mode Transport Layer (Exclusive Host Lock)"]
    T1["1. WebRTC P2P\nUDP + STUN/TURN + DTLS-SRTP"]
    T2["2. QUIC / Raw UDP\nRust quinn · TLS 1.3 · 0-RTT"]
    T3["3. WireGuard Mesh\nPrivate UDP Tunnel Routing"]
    T4["4. Direct LAN\nZero-Server Local TCP/UDP + Discovery"]
  end

  UI <-->|Tauri IPC Commands & Events| CORE
  CAP --> NET
  INP <--> NET
  PERM --> INP
  PERM --> XFER
  AUTH --> NET
  XFER --> NET
```

---

## 1. 4-Mode Adaptive Transport Layer

Zonu Share lets the host workstation choose the optimal transport protocol on demand, enforcing an **exclusive host-mode lock** (stop the active host listener before switching modes to prevent dual-controller conflicts) while allowing **multi-session outgoing connections** from the controller side:

| Order | Transport Mode | Stack & Encryption | Best For |
| :---: | --- | --- | --- |
| **1** | **WebRTC P2P** | ICE/UDP + STUN/TURN · `DTLS-SRTP` E2E | Instant internet remote support across home/office NATs without port forwarding. |
| **2** | **QUIC / Raw UDP** | Native Rust `quinn` · `TLS 1.3` · `0-RTT` | Native maximum speed with multiplexed streams and zero head-of-line blocking. |
| **3** | **WireGuard Mesh** | UDP Tunnel interface auto-detection (`wg` / Tailscale) | Ultra-fast private mesh networks, remote servers, and homelabs. |
| **4** | **Direct LAN** | Local TCP/UDP + HMAC-SHA256 challenge-response | Zero-internet Gigabit Wi-Fi / Ethernet control with sub-5 ms latency. |

---

## 2. High-Speed Video Capture & Hardware Encoding

- **Windows:** **DXGI Desktop Duplication** captures dirty screen regions directly from the GPU framebuffer, paired with **H.264 Hardware Encoding (Media Foundation / NVENC / QuickSync)** and configurable **30 / 60 / 120 FPS** pacing plus **YUV 4:2:0 (Fast)** or **YUV 4:4:4 (Crisp Text)** chroma modes.
- **macOS / Linux:** Hardware-accelerated **VideoToolbox** and **VAAPI** codec negotiation with adaptive bitrate scaling based on measured frame time and RTT.
- **On-Demand Execution:** Capture pipelines, listeners, and background threads stay completely dormant until explicitly started by the user — ensuring near-zero idle CPU/RAM usage in the System Tray.

---

## 3. Host-Side Security & `PermissionGuard`

- **Dual Password Vault:** Separate **Temporary Password** (auto-rotated after every session, configurable 6–16 chars) and **Permanent Password** (stored locally as an **Argon2id** hash — never plaintext, never uploaded to any cloud).
- **Brute-Force Lockout:** Automatic cooldown lockout after configurable consecutive failed authentication attempts (default: 5 tries).
- **Engine-Enforced `PermissionGuard`:** All 8 session permissions (`Input Control`, `System Audio`, `Microphone`, `Clipboard`, `File Transfer`, `Privacy Screen`, `Screen Recording`, `View Only`) are validated in Rust before executing any remote command.
- **View Only + Microphone Rule:** Enabling `View Only` atomically blocks all interactive controls (input, clipboard, file transfer, recording, privacy screen) while intentionally keeping **`Microphone`** enabled for live voice walkthroughs.
- **Tray & Close Protection:** Closing the window during an active remote session or file share automatically minimizes Zonu Share to the **System Tray** so live work is never disrupted; closing while idle presents a 3-way **Exit Dialog** (`Background Process`, `Exit`, `Cancel`).

---

## 4. Hardened File Transfer & Browser Sharing Engine

- **1 MB Chunked Raw-Binary Streams:** Transfers files directly over Threaded TCP, LAN Wi-Fi, WireGuard, or on-demand Cloudflare HTTPS Tunnel without Base64 inflation.
- **Browser Portal Hardening:** Every HTTP/LAN/Tunnel file share enforces CSPRNG session tokens, strict CSRF origin checks, canonical path-traversal & symlink sandboxing, and confirmation dialogs before stopping active shares.

---

## 5. Cross-Platform Packaging & Integrity

- **Single Codebase, 4 Native Targets:** Windows (`x64` Setup `.exe`, `.msi`, Standalone Portable `.exe`), macOS (`Universal` Apple Silicon + Intel `.dmg`), Linux (`x64` `.deb`, `.rpm`, `.AppImage`), and Android (`Universal` `ARM64 + ARMv7` production-signed `.apk`).
- **Zero Telemetry & Offline Legal Suite:** Zero analytics SDKs, zero crash-reporting beacons, and full offline Privacy Policy, Terms, Freeware License, and User Guide bundled inside the binary.
