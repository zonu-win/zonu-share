# Frequently Asked Questions (FAQ) — Zonu Share

### Is Zonu Share really 100% free for personal and commercial use?
Yes. **Zonu Share** is **100% Freeware** — free forever for both personal and commercial use, with zero subscriptions, zero time limits, zero nag popups, and zero telemetry. Source code is proprietary (closed-source freeware EULA, not MIT).

### Do I need to create an account or sign in?
No. Zonu Share generates a local 9-digit Workstation Access ID and rotating Temporary Password on your machine. No email, cloud account, or login is ever required.

### What is the difference between the 4 Transport Modes?
- **WebRTC P2P:** Best default for internet connections across NAT/firewalls.
- **QUIC / Raw UDP:** Native Rust `quinn` TLS 1.3 0-RTT transport for maximum frame rate and lowest latency.
- **WireGuard Mesh:** Routes over your existing WireGuard or Tailscale VPN interface.
- **Direct LAN:** Pure local Wi-Fi/Ethernet connection for gigabit speed without internet.

### What happens when View Only mode is turned on?
The Rust **PermissionGuard** blocks all remote mouse/keyboard input, clipboard sync, file transfers, and system actions. Only **Microphone** voice communication can remain enabled so you can talk while presenting.

### Why didn't the app quit when I clicked the Close (`×`) button?
If any remote session, transport listener, LAN file server, or Quick Tunnel is active, Zonu Share minimizes silently to the **System Tray** to protect your active connections. When idle, clicking `×` shows the 3-option Exit Confirmation dialog (`Background Process`, `Exit`, `Cancel`).

### How can I verify that my download is genuine?
Check the file's SHA-256 hash against [`SHA256SUMS.txt`](../SHA256SUMS.txt) or use the local in-browser verifier at [share.zonu.win/download](https://share.zonu.win/download).
