# Security Policy — Zonu Share

## Supported Versions

| Version | Supported |
| --- | :---: |
| `v1.0.x` | Yes |

## Security Architecture

Zonu Share is engineered around a **local-first, zero-telemetry, defense-in-depth** Rust + Tauri v2 architecture:

- **Argon2id Password Hashing:** Permanent unattended access passwords are hashed with Argon2id (`m=19456 KiB, t=2, p=1`) and verified in constant time. Temporary session passwords rotate automatically on demand or per session.
- **HMAC-SHA256 Pairing & Token Auth:** LAN signaling, remote pairing handshakes, and file transfer channels enforce HMAC-SHA256 authentication and CSPRNG session tokens (`getrandom`).
- **Transport Encryption:** QUIC / Raw UDP (`quinn` + `rustls` TLS 1.3), WebRTC DTLS-SRTP, WireGuard UDP tunnels, and HTTPS Cloudflare Quick Tunnels protect traffic in transit.
- **View-Only PermissionGuard:** Enabling **View Only** enforces a Rust-side permission lock blocking all remote mouse/keyboard input, clipboard sync, file transfers, and host actions while keeping only optional **Microphone** audio available.
- **Symlink & Path-Traversal Sandboxing:** The LAN file server and partner file browser canonicalize paths and block symlink escapes, path traversal (`..`), and CSRF requests.
- **Strict WebView Hardening:** Content Security Policy (`default-src 'self'`), prototype freezing (`freezePrototype: true`), and zero third-party analytics or tracking SDKs.
- **Zero Cloud Accounts & Zero Telemetry:** No user registration, no cloud credential storage, and no background phone-home telemetry.

## Verifying Official Releases

Always verify downloaded binaries against the official [`SHA256SUMS.txt`](./SHA256SUMS.txt) published with each GitHub Release and on [share.zonu.win/download](https://share.zonu.win/download):

```powershell
# Windows (PowerShell)
Get-FileHash .\zonu-share-setup.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 zonu-share.dmg

# Linux
sha256sum -c SHA256SUMS.txt
```

## Reporting a Vulnerability

If you discover a security vulnerability in Zonu Share, please report it responsibly **privately** via email rather than opening a public GitHub issue:

- **Security Contact:** `info@zonu.win`
- **Subject:** `[Security] Zonu Share — <short description>`
- **Response Target:** Initial acknowledgement within 48 hours.
