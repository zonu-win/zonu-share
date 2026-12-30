# Zonu Share Visual Walkthrough & Screenshots

A complete 12-screen visual tour of **Zonu Share v1.0.0** — covering the desktop host & controller interface (Light & Dark themes), the **3-Edge Collapsible Remote HUD** with live screen annotations, file share & chat drawers, incoming connection permission approval, high-speed bidirectional file transfer, trusted device address book, Argon2id dual-password security vault, session audit log, hardware-accelerated engine settings, NAT & relay diagnostics, offline user guide, and runtime specifications.

---

## 1. Connect & Share (Light Mode)

![Connect & Share — Light Mode](../.github/assets/screenshots/01-connect-and-share-light.png)

- **4-Mode Transport Selector** — Switch on demand between **WebRTC P2P** (`UDP + STUN/TURN`), **QUIC / Raw UDP** (`Rust quinn`), **WireGuard Mesh** (`UDP Tunnel`), and **Direct LAN** (`TCP / UDP`), complete with a live hardware codec pill (`DXGI · H.264 HW (MFT) · 60 FPS`) and `Configure` button.
- **9-Digit Zonu Access ID** — Locally generated permanent workstation ID with one-click **`Copy ID`**, **`Copy Invite`**, and scannable **QR Code** pairing.
- **Dual Password Authentication** — Configure independent **Temporary Password** (auto-rotated after each session) and **Permanent Password** (unattended access), with **`Both Passwords`**, **`Temporary Only`**, and **`Permanent Only`** mode tabs.
- **8 Real-Time Session Permissions** — Granular toggles for `Input Control`, `System Audio`, `Microphone`, `Clipboard`, `File Transfer`, `Privacy Screen`, `Screen Recording`, and **`View Only`** (which automatically locks all interactive controls while keeping `Microphone` available for voice guidance).
- **Connect to Remote Device & Live Connection Pipeline** — Enter any partner's 9-digit Zonu ID, choose **`Full Control`**, **`View Only`**, or **`File Sync`**, toggle **`Low-Latency Direct Tunnel`**, and inspect the live transport pipeline (`This PC → Transport → Partner`, capture engine, hardware codec, active endpoint, and encryption status).

---

## 2. Connect & Share (Dark Mode & Compact Sidebar)

![Connect & Share — Dark Mode & Compact Sidebar](../.github/assets/screenshots/02-connect-and-share-dark.png)

- **Full Dark Mode Theme** — High-contrast, low-glare dark palette synced across every screen, modal, remote HUD drawer, and system dialog.
- **Collapsible Icon-Only Sidebar** — Collapse the navigation rail into a slim icon bar to maximize screen real estate while keeping every module, theme toggle, Support & Donate, and Developer Website button one click away.

---

## 3. Active Remote Desktop Session — 3-Edge Collapsible HUD

![Active Remote Desktop Session — 3-Edge Collapsible HUD](../.github/assets/screenshots/03-remote-hud-3-edge-session.jpg)

- **Multi-Session Tab Strip** — Control multiple partner workstations simultaneously from a single window, switching between active live streams with one click.
- **Top Edge Control Pill** — Collapsible toolbar with **`Rec`** (local screen recording), **`Shot`** (instant screenshot capture), freehand pen/arrow/box/text **Screen Annotation** tools, undo/clear, and live FPS/latency telemetry (`Display 1`, `Fit`, `Auto`, `Actions`, `End`).
- **Left Edge — Live File Share Drawer** — Drag-and-drop files directly into the active remote session vault with zero Base64 overhead, live transfer counter, and one-click folder reveal.
- **Right Edge — Real-Time Session Chat** — Built-in partner messaging panel with quick-reply chips (`Checking this now`, `Looks good!`, `Sharing file now`) for seamless remote support without switching apps.

---

## 4. Incoming Connection Request & Per-Session Permission Guard

![Incoming Connection Request Modal](../.github/assets/screenshots/04-incoming-connection-request.png)

- **Explicit Host Approval** — Every attended connection displays the caller's 9-digit Access ID, operating system, and transport route before any screen frame or input event is shared.
- **Pre-Accept Permission Toggles** — Fine-tune all 8 permissions (`Input Control`, `System Audio`, `Microphone`, `Clipboard`, `File Transfer`, `Privacy Screen`, `Screen Recording`, `View Only`) directly inside the prompt.
- **3-Action Decision Bar** — Choose **`Decline`**, **`Accept View Only`** (instant read-only observation with microphone preserved), or **`Accept Session`**.

---

## 5. High-Speed Bidirectional File Transfer

![High-Speed Bidirectional File Transfer](../.github/assets/screenshots/05-file-transfer-bidirectional.png)

- **1 MB Chunked Raw-Binary Stream** — Direct binary transfers over Threaded TCP, Gigabit LAN Wi-Fi, WireGuard Mesh, or Cloudflare HTTPS Tunnel with zero Base64 encoding overhead.
- **6 Dedicated Views** — Switch cleanly between **`Partner Folder`**, **`My Shared Folder`**, **`Both Sides (Split)`** (`2-Way`), **`Tunnel & Wi-Fi Link`**, **`Live Stream Queue`**, and **`Folder Locations`**.
- **Custom Save Paths & Drag-and-Drop Zone** — Set independent local and partner destination folders, search files by name, create new folders, and send/open/delete files with instant confirmation guards.

---

## 6. Saved Devices & Trusted Workstations

![Saved Devices & Trusted Workstations](../.github/assets/screenshots/06-saved-devices-address-book.png)

- **Organized Address Book** — Categorize workstations across **`All Devices`**, **`Online Now`**, **`Favorites`**, **`Workstations`**, **`Personal PCs`**, **`Mobile Units`**, and **`Servers & Nodes`**.
- **Fast Search & View Switching** — Filter by friendly alias, OS, or 9-digit Zonu ID, toggle between Grid and List layouts, and add new trusted devices for one-click unattended reconnect and Wake-on-LAN.

---

## 7. Security & Access — Dual Password Vault & Access Control

![Security & Access](../.github/assets/screenshots/07-security-and-access-vault.png)

- **Dual Password Policies** — Manage **Temporary Password** length (`6–16 characters`) and auto-rotation rules (`Rotate after each session`, hourly, daily, or manual) alongside an **Argon2id-hashed Permanent Password** for unattended workstations.
- **Brute-Force Lockout & 2FA Policy** — Automatic lockout after failed attempts (`Lock after 5 failed tries`) plus **Privacy & Identity** fingerprint controls and **Access Control List (ACL)** whitelisting/blacklisting.

---

## 8. Session History & Auditable Connection Log

![Session History](../.github/assets/screenshots/08-session-history-audit-log.png)

- **Live Telemetry Summary Cards** — Track **Recorded Sessions**, **Average Frame Rate** (`DXGI / WebRTC`), **Median RTT Latency**, and **Cross-Platform Reach** (`Windows · macOS · Linux · Android`).
- **Search, Filter & CSV Export** — Filter by partner ID, direction (`All Directions`, Incoming, Outgoing), and mode (`Full Control`, `View Only`, `File Sync`), and export clean CSV audit reports locally.

---

## 9. Engine Settings — Video Stream & Hardware Encoding

![Engine Settings](../.github/assets/screenshots/09-engine-settings-hardware-codec.png)

- **Hardware-Accelerated Capture & Encoding** — Toggle **DXGI Desktop Duplication** and Windows Media Foundation H.264 / GDI fallback, Android MediaProjection, and platform codec profiles, pick target frame rate caps (`30 FPS`, `60 FPS`, `120 FPS`), and choose **YUV 4:2:0 (Fast)** or **YUV 4:4:4 (Crisp Text)**.
- **4 Configuration Sections** — **`Display & Codec`**, **`General & Startup`** (silent background startup, System Tray close guard), **`Audio & Input`** (Opus audio, clipboard sync), and **`Recording & Hotkeys`** with one-click **`Reset Defaults`**.

---

## 10. Network & Relays — NAT Traversal & LAN Discovery

![Network & Relays](../.github/assets/screenshots/10-network-and-relays.png)

- **Live Diagnostics Cards** — Real-time readout of Dual-Stack IPv4/IPv6 NAT readiness, LAN Direct TCP + SHA-256 Challenge status, DNS RTT, and Active Rendezvous Node.
- **Global Edge Relay Nodes & Latency Probing** — Measure latency across fallback relays (`Dhaka Local Exchange`, `Singapore Edge`, `Frankfurt Relay`, `Newark Edge`), configure a **Self-Hosted Server** or **Network Proxy**, and test **LAN Direct Signaling & HMAC-SHA256 Handshake** directly.

---

## 11. Built-In Offline User Guide

![Built-In Offline User Guide](../.github/assets/screenshots/11-offline-user-guide.png)

- **100% Offline Searchable Documentation** — Full step-by-step reference covering **`Quick Start`**, **`Transport Modes`**, **`Remote HUD`**, **`Security & Guards`**, **`File Transfer`**, **`Tray & Close Guard`**, and **`Settings & Network`**.
- **Quick Shortcuts & Deep Links** — Built-in hotkey cheat sheet (`F11` Fullscreen HUD, `Esc` Close modals, `Ctrl+Shift+F` Toggle fullscreen) and instant jump buttons to every feature workspace.

---

## 12. About, Updates & Runtime Specifications

![About & Updates](../.github/assets/screenshots/12-about-and-runtime-specs.png)

- **Complete Offline Legal & License Suite** — Read the **Architecture**, **Privacy Policy**, **Terms & Conditions**, and **100% Freeware License** directly inside the app with zero internet connection required.
- **Device & Runtime Specifications** — Inspect Host Device Name, Permanent Zonu ID, OS/CPU core count, Security Fingerprint (`SHA256:...`), Tauri 2 + Rust Engine Bridge status, and export diagnostics (`Export Info (.txt)`, `Diagnostics (.json)`, `Copy to Clipboard`).
