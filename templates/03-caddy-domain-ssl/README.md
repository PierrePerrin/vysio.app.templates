# 🌐 Template 03: Custom Domain with Automatic HTTPS (Caddy Reverse Proxy)

Production-ready setup for hosting `code-server` on a VPS with automatic free SSL certificates from Let's Encrypt managed by Caddy.

## 🚀 Setup Instructions

1. Point your domain's DNS `A` record (e.g. `code.yourdomain.com`) to your VPS IP address.
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Set your `DOMAIN_NAME` and secret `PASSWORD` in `.env`.
4. Launch the stack:
   ```bash
   docker compose up -d
   ```
5. On your iPad:
   - Open **Vysio** and enter your workspace URL: `https://code.yourdomain.com`.
   - Enter your password to log in!
