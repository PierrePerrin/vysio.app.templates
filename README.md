<div align="center">

  # ⚡ Vysio Templates & Self-Hosting Starter Kits

  **Ready-to-deploy Docker Compose templates for running `code-server` optimized for Vysio on iPad.**

  [![Website](https://img.shields.io/badge/Website-vysio.app-111827?style=for-the-badge&logo=safari&logoColor=white)](https://vysio.app)
  [![TestFlight Beta](https://img.shields.io/badge/TestFlight-Join%20Beta-0A84FF?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/6UZqZvdA)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

  <br />

  [📱 Website](https://vysio.app) • [🧪 Join TestFlight Beta](https://testflight.apple.com/join/6UZqZvdA) • [💬 Report an Issue](https://github.com/PierrePerrin/vysio.app.feedback/issues)

</div>

---

## 📦 Included Templates

Choose the deployment template that matches your self-hosting environment:

| Template | Auth Strategy | Recommended For | Network Setup |
| :--- | :--- | :--- | :--- |
| [**`01-quickstart-password`**](./templates/01-quickstart-password) | Static Password | Quick local testing & private LAN | Local port mapping (`:8080`) |
| [**`02-tailscale-mesh`**](./templates/02-tailscale-mesh) | Password + Tailscale | Secure remote access without open ports | Private Tailnet WireGuard Mesh |
| [**`03-caddy-domain-ssl`**](./templates/03-caddy-domain-ssl) | Password + Let's Encrypt | VPS hosting with custom domain | Caddy Reverse Proxy (`:80 / :443`) |
| [**`04-github-oauth`**](./templates/04-github-oauth) | GitHub Single Sign-On | GitHub OAuth 2.0 authentication | `oauth2-proxy` + Reverse Proxy |

---

## ⌨️ Pre-Configured iPad Settings

All templates can be paired with our iPad-optimized VS Code settings file: [`common/settings.json`](./common/settings.json).

These settings include:
- **Smooth Cursor & Touch Animations**: Enhanced scrolling and editing responsiveness.
- **Keyboard Event Dispatch**: Fixed keycode mappings for Magic Keyboard layouts on iPadOS.
- **WebGL Acceleration Tweaks**: Optimized WebKit rendering stability for mobile webviews.

### How to Apply iPad Settings:
Copy [`common/settings.json`](./common/settings.json) into your `code-server` configuration directory under `/config/data/User/settings.json`.

---

## 🚀 Quickstart Example (Option 1)

```bash
git clone https://github.com/PierrePerrin/vysio.app.templates.git
cd vysio.app.templates/templates/01-quickstart-password

cp .env.example .env
# Edit .env and set your password

docker compose up -d
```

Open **Vysio** on your iPad, add your server URL `http://<server-ip>:8080`, and enter your password!

---

## 📄 License

This repository is licensed under the [MIT License](./LICENSE).
