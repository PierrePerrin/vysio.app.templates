# 🔒 Template 02: Tailscale Private Mesh Network Setup

Connect your iPad to `code-server` securely from anywhere in the world **without opening public ports** or configuring port forwarding.

## 🌟 Advantages
- Zero exposed public ports.
- Encrypted WireGuard-based private connection.
- Works across cellular networks, coffee shop Wi-Fi, and firewall-restricted networks.

## 🚀 Setup Instructions

1. Obtain a **Tailscale Auth Key** from your [Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys).
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Set `TS_AUTHKEY` and your preferred `PASSWORD` in `.env`.
4. Launch the stack:
   ```bash
   docker compose up -d
   ```
5. On your iPad:
   - Ensure the **Tailscale app for iOS/iPadOS** is connected to your Tailnet.
   - Open **Vysio** and add your workspace URL: `http://vysio-code-server:8443` (or use your Tailscale IP `http://100.x.y.z:8443`).
