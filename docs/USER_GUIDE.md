# Zonu Share Complete User Guide (All 9 Modules)

A complete button-by-button reference for **Zonu Share v1.0.0** across Windows, macOS, Linux, and Android.

---

## 1. Connect & Share (Main Workspace)

The home screen is split cleanly into two halves: **This Workstation · Allow Remote Access** (Host) on the left and **Connect to Remote Device** (Controller) on the right.

### Host Panel (Allow Remote Access)
- **Transport Mode Selector (`WebRTC P2P`, `QUIC / Raw UDP`, `WireGuard Mesh`, `Direct LAN`):**
  - **WebRTC P2P:** Ready immediately using ICE/UDP + STUN/TURN (`DTLS-SRTP` E2E).
  - **QUIC / Raw UDP, WireGuard Mesh, Direct LAN:** Listeners start **on demand** — your 9-digit Access ID is partially masked until you click **Start**, and you must click **Stop** before switching to another host mode.
  - **`Configure`:** Opens fine-grained port, relay, and WireGuard interface settings.
- **Your Zonu Access ID:** Permanent 9-digit workstation ID with **`Copy ID`**, **`Copy Invite`** (shares ID + endpoint details), and **QR Code** modal.
- **Dual Password Authentication (`Both Passwords` | `Temporary Only` | `Permanent Only`):**
  - **Temporary Password:** Auto-rotated one-time PIN with Show/Hide, Copy, and instant Regenerate buttons.
  - **Permanent Password:** Optional Argon2id-hashed password for unattended access.
- **Session Permissions (8 Live Toggles):**
  - `Input Control`, `System Audio`, `Microphone`, `Clipboard`, `File Transfer`, `Privacy Screen`, `Screen Recording`, and **`View Only`**.
  - Enabling **`View Only`** automatically disables all interactive permissions while preserving **`Microphone`** for voice guidance.
- **`Start Local Screen Broadcast` & `Test Incoming Dialog`:** Preview the capture pipeline and incoming approval workflow locally.

### Controller Panel (Connect to Remote Device)
- **Partner Access ID:** Enter any 9-digit Zonu ID (or paste from clipboard).
- **Connection Mode:** Choose **`Full Control`**, **`View Only`**, or **`File Sync`**.
- **Low-Latency Direct Tunnel:** Prioritizes UDP/QUIC hole punching and 60 FPS hardware decoding.
- **Live Connection Pipeline:** Real-time readout of `This PC → Active Transport → Partner`, Capture Engine (`DXGI Duplication`), Hardware Codec (`H.264 HW · 60 FPS`), Active Endpoint, and Tunnel Security.
- **Multi-Session Support:** Connect to multiple partner IDs simultaneously; optionally assign a friendly device name on connect to save it in **Saved Devices**. Active connections appear in the live connections strip and inside the Remote HUD tab bar.

---

## 2. Active Remote Session — 3-Edge Collapsible HUD

When connected to one or more partner screens, Zonu Share switches to the full-viewport Remote HUD:
- **Top Session Tab Strip:** Switch between multiple live partner sessions, view FPS/latency/codec badges, switch displays (`Display 1`), toggle scaling (`Fit` / `1:1`), `Auto` quality, `Actions`, audio/mic mute, and `End` session (with confirmation guard).
- **Top Edge Arrow:** Slides down the compact **Screen Recording (`Rec`)**, **Instant Screenshot (`Shot`)**, and **Live Annotation** toolbar (pen, arrow, rectangle, highlighter, text, undo, clear).
- **Left Edge Arrow:** Slides out the **Live File Share** drag-and-drop vault for instant binary transfers without leaving the remote screen.
- **Right Edge Arrow:** Slides out the **Real-Time Session Chat** panel with one-click quick replies.
- **Shortcuts:** `F11` or `Ctrl+Shift+F` toggles fullscreen; `Esc` closes active modals.

---

## 3. Saved Devices

Manage your trusted workstation address book across **All Devices**, **Online Now**, **Favorites**, **Workstations**, **Personal PCs**, **Mobile Units**, and **Servers & Nodes**:
- Search by alias, OS, or 9-digit Zonu ID.
- Toggle Grid or List layouts and click **`+ Add Device`** for one-click unattended reconnect and Wake-on-LAN.

---

## 4. File Transfer

High-speed **1 MB chunked raw-binary streaming** with zero Base64 overhead:
- **Partner Folder:** Browse and pull files directly from a connected partner's shared folder.
- **My Shared Folder:** Manage your local shared directory (`C:\Users\<user>\Downloads\Zonu Share` by default) with `Explorer`, `Change Location`, `New Folder`, `Send`, `Open`, and `Delete`.
- **Both Sides (Split):** 2-way side-by-side commander view.
- **Tunnel & Wi-Fi Link:** Share your folder to any browser via LAN IP or encrypted Cloudflare HTTPS Tunnel with QR code + direct link and confirmation guard on stop.
- **Live Stream Queue & Folder Locations:** Monitor active chunk transfers and customize default save directories.

---

## 5. Security & Access

- **Dual Passwords:** Set temporary PIN length (`6–16 characters`), auto-rotation cadence (`After each session`, hourly, daily, manual), permanent unattended Argon2id password, brute-force lockout threshold (default `5 failed tries`), and 2FA TOTP preference.
- **Privacy & Identity:** Inspect your cryptographic `SHA256` device fingerprint and reset identity keys if needed.
- **Access Control List (ACL):** Whitelist trusted Zonu IDs or block unwanted callers permanently.

---

## 6. Session History

Auditable local connection log tracking **Recorded Sessions**, **Average Frame Rate**, **Median RTT Latency**, and **Cross-Platform Reach**, with direction/mode filters and one-click **`Export CSV`**.

---

## 7. Engine Settings

- **Display & Codec:** Optimization preset (`Auto` / `Quality` / `Speed`), Target FPS Cap (`30` / `60` / `120 FPS`), Preferred Video Codec, Chroma Subsampling (`YUV 4:2:0` vs `YUV 4:4:4 Crisp Text`), **Hardware GPU Acceleration** (`NVENC / VideoToolbox / VAAPI`), and **Adaptive Bitrate Scaling**.
- **General & Startup:** Theme (Light / Dark), silent background autostart, and System Tray behavior.
- **Audio & Input:** Opus audio stream tuning, microphone device selection, and clipboard sync rules.
- **Recording & Hotkeys:** Recording output folder, format options, and keyboard shortcuts.

---

## 8. Network & Relays

- **Edge Relay Nodes:** Measure RTT latency to regional fallback relays (`Dhaka`, `Singapore`, `Frankfurt`, `Newark`) used only when strict corporate firewalls block direct UDP P2P.
- **Self-Hosted Server & Network Proxy:** Point Zonu Share at your own private signaling/relay node or corporate HTTP/SOCKS5 proxy.
- **LAN Direct Signaling & Peer Discovery:** Start zero-server local Wi-Fi discovery and run **`Verify Direct Handshake`** to test HMAC-SHA256 challenge-response pairing.

---

## 9. User Guide, Zonu Organisation & About

- **User Guide:** Built-in searchable offline guide with shortcut cheat sheet.
- **Zonu Organisation:** Quick links to the Zonu.Win freeware ecosystem.
- **About & Updates:** Offline **Architecture**, **Privacy Policy**, **Terms & Conditions**, **100% Freeware License**, live **Device & Runtime Specifications**, **`Export Info (.txt)`**, **`Diagnostics (.json)`**, **`Check for Updates`**, and **`Support & Donate`**.
