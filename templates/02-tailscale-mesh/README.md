# 🔒 Template 02: Tailscale private network

Reach `code-server` from your iPad or iPhone anywhere, **without opening a port** on your router. Tailscale gives it a private address and a trusted HTTPS certificate.

## 🌟 Why this one
- No public port: only devices in your tailnet can reach the server.
- WireGuard encryption, on Wi-Fi and cellular.
- Real HTTPS, which VS Code needs for its live connection, extension panels and clipboard.

## 🚀 Setup

1. In the [DNS page of the Tailscale admin console](https://login.tailscale.com/admin/dns), turn on **MagicDNS** and **HTTPS Certificates**.
2. Create an **auth key** in [Settings › Keys](https://login.tailscale.com/admin/settings/keys).
3. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
4. Set `TS_AUTHKEY` and your own `PASSWORD` in `.env`.
5. Start the stack:
   ```bash
   docker compose up -d
   ```
6. On your iPad or iPhone:
   - Install the **Tailscale** app and connect it to the same tailnet.
   - In **Vysio**, add a custom server with `https://vysio-code-server.<your-tailnet>.ts.net`. Your tailnet's name is on the same DNS page.
   - Enter your password.

The first visit can take a few seconds, while Tailscale gets the certificate.

## 🩺 The editor stays blank

- Use the full `https://….ts.net` name, not the `100.x.y.z` address or the short name: the certificate only covers the full name.
- Check that the Tailscale app is connected on the iPad or iPhone.
- Check that HTTPS works on the server's side:
  ```bash
  docker exec vysio-tailscale tailscale serve status
  ```
