# 🐙 Template 04: Sign in with GitHub

Protects `code-server` with your GitHub account instead of a password, through [`oauth2-proxy`](https://oauth2-proxy.github.io/oauth2-proxy/). Only the GitHub accounts you list get in. [Caddy](https://caddyserver.com) serves it all over HTTPS on your domain.

> [!WARNING]
> **Already using this template? Look for `GITHUB_USERS` in your `docker-compose.yml`.** If it isn't there, you have the first version, which didn't restrict who could sign in: once running, it accepted **any** GitHub account, and `code-server` gives a full terminal. Update to this version.

## 🚀 Setup

1. Point your domain's DNS `A` record (for example `code.example.com`) to your server's IP address, and open ports **80** and **443**.
2. On GitHub, register a **New OAuth app** in [Settings › Developer settings › OAuth Apps](https://github.com/settings/developers):
   - **Homepage URL**: `https://code.example.com`
   - **Authorization callback URL**: `https://code.example.com/oauth2/callback`
3. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
4. In `.env`, set `DOMAIN_NAME`, your GitHub username in `GITHUB_USERS`, and the app's `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`.
5. Generate the `COOKIE_SECRET` and paste it in `.env`:
   ```bash
   openssl rand -base64 32 | tr -- '+/' '-_'
   ```
6. Start the stack:
   ```bash
   docker compose up -d
   ```
7. In **Vysio**, on your iPad or iPhone, add a custom server with `https://code.example.com` and sign in with GitHub.

To check the restriction, sign in with a GitHub account that isn't in `GITHUB_USERS`: you must get an error page, not the editor.
