# 🔑 Template 01: Quickstart Password Authentication

The simplest and fastest setup for running `code-server` on a local machine or private VPS with password protection.

## 🚀 Quick Setup

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` and set your secret `PASSWORD`.
3. Start the container:
   ```bash
   docker compose up -d
   ```
4. Open **Vysio** on your iPad:
   - Add new workspace URL: `http://<your-server-ip>:8080` (or `https://` if behind SSL).
   - Enter your `PASSWORD` when prompted.
