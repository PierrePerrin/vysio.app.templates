# 🌐 Template 03: Your own domain, with automatic HTTPS

Runs `code-server` on a VPS behind [Caddy](https://caddyserver.com), which gets and renews a free certificate for your domain.

This server is on the public internet, and a password is all that protects a full terminal. Choose a long, unique one, or use [template 04](../04-github-oauth) to sign in with GitHub instead.

## 🚀 Setup

1. Point your domain's DNS `A` record (for example `code.example.com`) to your server's IP address.
2. Open ports **80** and **443** in the server's firewall. Caddy needs both to get the certificate.
3. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
4. Set `DOMAIN_NAME` and your own `PASSWORD` in `.env`.
5. Start the stack:
   ```bash
   docker compose up -d
   ```
6. In **Vysio**, on your iPad or iPhone, add a custom server with `https://code.example.com` and enter your password.
