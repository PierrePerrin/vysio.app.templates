# 🐙 Template 04: GitHub OAuth 2.0 Authentication

Secure your `code-server` instance using **GitHub Single Sign-On (SSO)** via `oauth2-proxy`.

## 🚀 Setup Instructions

1. Register a **New OAuth Application** on GitHub:
   - Go to [GitHub Developer Settings > OAuth Apps](https://github.com/settings/developers).
   - Set **Homepage URL**: `https://code.yourdomain.com`
   - Set **Authorization callback URL**: `https://code.yourdomain.com/oauth2/callback`
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Fill in `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, and generate a random `COOKIE_SECRET`:
   ```bash
   openssl rand -base64 32
   ```
4. Start the container stack:
   ```bash
   docker compose up -d
   ```
5. Open **Vysio** on your iPad, add your workspace URL (`https://code.yourdomain.com`), and authenticate with your GitHub account!
