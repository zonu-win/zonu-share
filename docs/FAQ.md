# Zonu Share Frequently Asked Questions (FAQ)

---

### 1. Is Zonu Share free? Is it open source?
**Zonu Share is 100% Freeware** — completely free forever for personal, educational, studio, and commercial use with zero subscriptions, zero ads, and zero "Commercial Use Detected" session timeouts. The application source code is **closed-source**; this repository hosts official compiled releases, documentation, SHA-256 verification checksums, and issue tracking only.

### 2. Do I need to create an account or log in?
**No.** Zonu Share generates a local 9-digit **Zonu Access ID** and cryptographic security fingerprint on your device. No email address, phone number, or cloud account is ever required.

### 3. Which transport mode should I use?
- **WebRTC P2P:** Best default for instant internet connections across firewalls and NATs.
- **QUIC / Raw UDP (`Rust quinn`):** Best for maximum native throughput with TLS 1.3 and 0-RTT reconnection.
- **WireGuard Mesh:** Best if both devices already share a WireGuard or Tailscale private tunnel.
- **Direct LAN (`TCP / UDP`):** Best on the same Wi-Fi or office Ethernet for sub-5 ms, zero-internet Gigabit performance.

### 4. Why is my Zonu Access ID partially masked in QUIC, WireGuard, or Direct LAN mode?
To keep your workstation quiet and secure by default, listeners for **QUIC**, **WireGuard**, and **Direct LAN** start **on demand**. Click **Start** on your chosen mode to activate the listener and reveal your full 9-digit Access ID and copy button. You must click **Stop** before switching to a different host transport mode.

### 5. Can I control multiple partner PCs at the same time?
**Yes.** While a host workstation locks to one incoming transport mode at a time to prevent conflicting remote inputs, you can connect **outward** to multiple partner Access IDs simultaneously. Each active connection appears as a live tab in the **Remote HUD** and in the **Live Connections** strip.

### 6. What happens when I turn on `View Only` mode?
Enabling **`View Only`** immediately blocks **Input Control**, **Clipboard**, **File Transfer**, **Privacy Screen**, and **Screen Recording** at the Rust engine level — while keeping **`Microphone`** unlocked so you can talk and guide the other person safely. Turning `View Only` off restores your normal permission switches automatically.

### 7. How does the 3-Edge Collapsible Remote HUD work?
During an active remote session, three subtle edge arrows keep the remote screen uncluttered:
- **Top Arrow:** Expands the **Screen Recording**, **Screenshot**, and **Live Annotation** (pen, arrow, shape, text) control bar.
- **Left Arrow:** Slides out the **Live File Share** drag-and-drop drawer.
- **Right Arrow:** Slides out the **Real-Time Session Chat** drawer.
Click any arrow again to tuck the panel cleanly out of sight, or press **`F11`** / **`Ctrl+Shift+F`** for full-screen mode.

### 8. What happens if I accidentally click the Close (`X`) button during an active session?
- **If a remote session or file share is active:** Zonu Share automatically minimizes to the **System Tray** instead of disconnecting your partner.
- **If no session is active:** A clean **Exit Dialog** asks whether you want to keep Zonu Share running as a **Background Process**, **Exit** completely, or **Cancel**.

### 9. Does Zonu Share upload my screen, passwords, or files to Zonu.Win servers?
**Never.** Zonu Share has zero cloud storage, zero analytics, and zero telemetry. Your Permanent Password is stored locally using **Argon2id**, screen streams travel peer-to-peer or through your chosen encrypted transport, and file transfers stream directly between devices.

### 10. How can I verify that my downloaded installer or APK is genuine?
Compare the SHA-256 hash of your downloaded file against [`SHA256SUMS.txt`](../SHA256SUMS.txt) or the official release manifest at `https://share.zonu.win/version.json`:
- **Windows (PowerShell):** `Get-FileHash .\zonu-share-setup.exe -Algorithm SHA256`
- **macOS:** `shasum -a 256 zonu-share.dmg`
- **Linux:** `sha256sum zonu-share.deb zonu-share.rpm zonu-share.AppImage zonu-share.apk`

### 11. Why does Windows SmartScreen or macOS Gatekeeper show a warning on first launch?
Because Zonu Share is independently published 100% Freeware without paid enterprise EV certificates. Always verify the **SHA-256 checksum** against [`SHA256SUMS.txt`](../SHA256SUMS.txt) before running. On Windows, click **More info → Run anyway**; on macOS, right-click the app → **Open**.

### 12. Where can I report a bug or security vulnerability?
- **Bugs & Feature Requests:** Open an issue in the repository Issue Tracker (or use the in-app **About & Updates → Report a Bug** button with **Copy Specs**).
- **Security Vulnerabilities:** Email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](../SECURITY.md)).
