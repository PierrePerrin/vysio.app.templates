<div align="center">

  <img src="assets/vysio-icon.png" alt="Vysio app icon" width="128" />

  # Vysio Templates

  **Run VS Code on your own server with `code-server`, and open it in Vysio on iPhone and iPad.**

  [![App Store](https://img.shields.io/badge/App%20Store-Download%20Vysio-0A84FF?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6755116840)
  [![Website](https://img.shields.io/badge/Website-vysio.app-111827?style=for-the-badge&logo=safari&logoColor=white)](https://vysio.app)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

  <br />

  [📖 Step-by-step guide](https://vysio.app/en/blog/self-hosted-code-server-ssh-ipad-vysio) • [💬 Ask a question](https://github.com/PierrePerrin/vysio.app.feedback/discussions) • [🐛 Report a problem](https://github.com/PierrePerrin/vysio.app.feedback/issues/new?template=bug_report.yml)

</div>

---

## 📦 Pick a template

Each one is a Docker Compose setup. You need a machine that stays on (a home server, a Mac mini, a VPS) with [Docker](https://docs.docker.com/get-started/get-docker/).

| Template | Sign-in | Best for | Address in Vysio |
| :--- | :--- | :--- | :--- |
| [**`02-tailscale-mesh`**](./templates/02-tailscale-mesh) | Password + your tailnet | **Most people.** Reach home from anywhere, without opening a port | `https://….ts.net` |
| [**`03-caddy-domain-ssl`**](./templates/03-caddy-domain-ssl) | Password | A VPS with your own domain | `https://code.example.com` |
| [**`04-github-oauth`**](./templates/04-github-oauth) | Your GitHub account | The same, without a password to remember | `https://code.example.com` |
| [**`01-quickstart-password`**](./templates/01-quickstart-password) | Password | A first try on your own network, in a computer's browser | None: plain HTTP |

**HTTPS matters.** Over plain `http://`, iPadOS and iOS can block VS Code's live connection, and the editor stays blank. Templates 02, 03 and 04 all serve `code-server` with a trusted certificate.

---

## 📱 Open it in Vysio

1. Start a template and check that its address opens in a browser.
2. In Vysio, go to **Settings › Accounts › Add Account › Custom Server** and enter the full address, starting with `https://`.
3. Sign in as you would in a browser. The server opens in a tab, and VS Code gets its own shortcuts: `Cmd+P`, `Cmd+Shift+P`, `Cmd+W`…

Custom servers are part of **Vysio Pro**. In the free version, you can still open the address in a normal web tab, where `Cmd+W` closes the tab.

---

## Which code server?

Several products have nearly the same name. This is what each one is, and how to open it in Vysio:

| Product | Made by | Where your code runs | In Vysio |
| :--- | :--- | :--- | :--- |
| [**code-server**](https://github.com/coder/code-server) | Coder, open source | Your own machine | Custom Server. **This is what these templates install.** |
| [**openvscode-server**](https://github.com/gitpod-io/openvscode-server) | Gitpod, open source | Your own machine | Custom Server, over HTTPS too |
| [**VS Code Server**](https://code.visualstudio.com/docs/remote/vscode-server) (`code tunnel`) | Microsoft | Your own machine | Open the `vscode.dev/tunnel/…` link it gives you |
| [**GitHub Codespaces**](https://github.com/features/codespaces) | GitHub (Microsoft) | GitHub's cloud | Sign in with GitHub. There's no server to set up |
| [**vscode.dev**](https://vscode.dev) and **github.dev** | Microsoft | Only in the browser: no terminal | Open the address |

Links to `vscode.dev` and `github.dev` open with VS Code's shortcuts, in the free version too.

---

## ⌨️ Editor settings for iPad

[`common/settings.json`](./common/settings.json) works with every template:

- **Remapped keys work**: VS Code follows what you set in iPadOS, such as Caps Lock as Escape or Control.
- **Steadier terminal**: it's drawn without the GPU.
- **Files save by themselves**, one second after you stop typing.
- Smooth cursor and scrolling, zoom with `Ctrl` and the scroll wheel, and the Dark Modern theme.

To use it, run this in the template's folder, after its first start:

```bash
sudo cp ../../common/settings.json config/data/User/settings.json
```

It replaces the editor's current settings. Reload the page to see the change.

---

## 🩺 The editor stays blank

- The address must start with `https://`, with a certificate your iPad or iPhone trusts. A self-signed one isn't enough.
- With Tailscale, use the full `https://….ts.net` name, not the `100.x.y.z` address.
- Open the same address in Safari. If it's blank there too, look at the server: `docker compose logs`.
- Still stuck? [Tell us how the server is reached](https://github.com/PierrePerrin/vysio.app.feedback/issues/new?template=bug_report.yml).

---

## 📄 License

[MIT](./LICENSE)
