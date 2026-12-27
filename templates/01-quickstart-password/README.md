# 🔑 Template 01: Quickstart with a password

The shortest way to run `code-server`: one container, one password, plain HTTP. Use it to check that everything runs, on your computer or on a network you trust.

> [!IMPORTANT]
> **For everyday use in Vysio, take [template 02](../02-tailscale-mesh) or [template 03](../03-caddy-domain-ssl).** They serve `code-server` over HTTPS. Over plain HTTP, iPadOS and iOS can block the editor's live connection, and you get a blank editor. Extension panels and the clipboard also need HTTPS. Never expose this template to the internet: the password travels unencrypted.

## 🚀 Setup

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` and set your own `PASSWORD`. The container doesn't start without one.
3. Start the container:
   ```bash
   docker compose up -d
   ```
4. Open `http://<your-server-ip>:8080` in a browser on the same network and enter your password.
