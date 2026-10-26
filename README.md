<div align="center">

  <img src="assets/vysio-icon.png" alt="Vysio app icon" width="128" />

  # ⚡ Vysio Templates & Self-Hosting Starter Kits

  **Ready-to-deploy Docker Compose templates for running `code-server` with Vysio on iPhone and iPad.**

  [![Website](https://img.shields.io/badge/Website-vysio.app-111827?style=for-the-badge&logo=safari&logoColor=white)](https://vysio.app)
  [![Waitlist](https://img.shields.io/badge/Waitlist-Join%20Early%20Access-0A84FF?style=for-the-badge&logo=apple&logoColor=white)](https://vysio.app)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

  <br />

  [📱 Website & Waitlist](https://vysio.app) • [💬 Report an Issue](https://github.com/PierrePerrin/vysio.app.feedback/issues)

</div>

---

## 🌐 About Vysio

Vysio is a developer browser for iPhone and iPad. Alongside the self-hosted `code-server` instances in these templates, the app includes:

- A native tabbed browser with private tabs, Reader, bookmarks, history, and downloads.
- A built-in Web Inspector for DOM/CSS editing, console, and network debugging.
- GitHub Codespaces, self-hosted `code-server`, and SSH terminal tabs.
- An Omnibar and Agent for browser/workspace actions and page or history answers.
- Keychain-backed credentials, Face ID/Touch ID app lock, and iCloud sync for bookmarks and history.
- Magic Keyboard shortcuts and multi-window support on iPad.

Learn more about [Vysio](https://vysio.app) or browse the [app source](https://github.com/PierrePerrin/vysio).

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

Open **Vysio** on your iPhone or iPad, add your server URL `http://<server-ip>:8080`, and enter your password!

---

## 📄 License

This repository is licensed under the [MIT License](./LICENSE).
