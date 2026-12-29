# Architecture — Zonu Share

Zonu Share is built as a lightweight, memory-safe **Rust + Tauri v2** desktop and mobile application paired with an on-demand **React 19 + TypeScript** interface.

## Core Engine Layers (`src-tauri/src/engine/`)

| Layer | Responsibility | Key Technologies |
| --- | --- | --- |
| **4-Mode Transport Router** | Selects & manages the active remote connection transport with strict single-listener safety | WebRTC P2P (UDP + STUN/TURN), QUIC / Raw UDP (`quinn` + `rustls` TLS 1.3), WireGuard Mesh UDP auto-detection, Direct LAN TCP/UDP |
| **Capture & Encoding Pipeline** | Low-latency desktop frame capture up to 60 FPS with automatic fallback | Windows DXGI Desktop Duplication + Media Foundation H.264 HW encoding, GDI/JPEG fallback |
| **Authentication & Identity** | 9-digit Workstation Access ID, Dual Passwords, and pairing verification | `argon2` (Argon2id), `sha2` (HMAC-SHA256), `getrandom` CSPRNG tokens |
| **PermissionGuard** | Enforces host session rules in Rust before executing any remote event | View-Only lock (blocks input, clipboard, files; keeps Microphone optional), Privacy Screen, Screen Recording gate |
| **Multi-Channel File Transfer** | Direct folder browsing, drag-and-drop transfer, and browser sharing | Local Wi-Fi (LAN) HTTP server, WireGuard routing, Cloudflare Quick Tunnel HTTPS, symlink & CSRF sandboxing |
| **System Lifecycle** | Zero-waste background operation and safe exit protection | Native System Tray (`tray-icon`), `--autostart` silent boot, active-connection close guard |

## On-Demand Resource Model

- No transport listeners, screen capture threads, LAN HTTP servers, or Cloudflare tunnels run until explicitly started by the user.
- When idle in the System Tray, Zonu Share consumes minimal RAM and zero capture CPU.
- Closing the main window during an active session or file share automatically hides to the System Tray without dropping connections; closing while idle presents the 3-option Exit Confirmation modal (`Background Process`, `Exit`, `Cancel`).
