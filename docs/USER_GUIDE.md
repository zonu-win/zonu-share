# User Guide — Zonu Share

Complete step-by-step guide to installing, configuring, and using **Zonu Share v1.0.0** across Windows, macOS, Linux, and Android.

## 1. Choosing a Transport Mode

Open **Connect & Share** to select one of the four transport modes above your **Zonu Access ID**:

1. **WebRTC P2P (`UDP + STUN/TURN`)** — Easiest default mode for remote internet connections through routers and NATs.
2. **QUIC / Raw UDP (`Rust quinn`)** — Native maximum speed with TLS 1.3 0-RTT for ultra-low-latency 60 FPS remote control. Click **Start QUIC** to reveal your full Access ID and activate the listener.
3. **WireGuard Mesh (`UDP Tunnel`)** — Routes directly over an active WireGuard or Tailscale mesh interface.
4. **Direct LAN (`TCP / UDP`)** — Ultra-high-speed zero-internet remote control on the same Wi-Fi or Ethernet network.

> Only one host listener runs at a time to prevent conflicting incoming controls. Stop the active mode before switching to another host mode. You can still connect outbound to **multiple partner computers simultaneously**.

## 2. Dual Password Security & Session Permissions

- **Temporary Password:** Auto-generated per session and rotatable with one click.
- **Permanent Password:** Stored locally using **Argon2id** hashing for trusted unattended workstation access.
- **View Only Toggle:** Immediately blocks all remote mouse, keyboard, clipboard, and file actions in Rust while allowing optional **Microphone** voice communication.

## 3. Using the 3-Edge Remote Session HUD

When connected to a remote computer, three discreet edge arrows appear around the viewport:

- **Top Arrow:** Expands the professional control bar with **Screen Recording** (Start/Pause/Stop), **Screenshot**, **Live Annotation / Markup**, **Display Switcher**, **Fit / 1:1 / Fullscreen**, **View Only**, and **Audio** controls.
- **Left Arrow:** Opens the **Live File Transfer** drawer to browse, upload, and download files directly with the remote partner.
- **Right Arrow:** Opens the **Session Chat** drawer for real-time messaging during support or collaboration.

## 4. Multi-Channel File Transfer

Switch to the **File Transfer** tab to share files or folders over:

- **Local Wi-Fi (LAN) Server:** Generates a direct IP URL and QR code for instant browser downloads/uploads on the same network.
- **Cloudflare Quick Tunnel (HTTPS):** Generates a worldwide encrypted HTTPS link and QR code with zero port forwarding.
- **WireGuard Mesh:** Shares directly across your private WireGuard IP.

## 5. System Tray & Safe Close Behavior

- **Active Connection / Share:** Clicking the window close button (`×`) minimizes Zonu Share silently to the **System Tray** so active sessions and transfers are never interrupted.
- **Idle State:** Clicking `×` opens the 3-option dialog: **Background Process**, **Exit**, or **Cancel**.
