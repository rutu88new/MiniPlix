# Two-Layer Telegram Bot System (Frontend Bot + Puppet Worker)

This repository contains a minimal, VPS-friendly implementation of a two-layer Telegram bot system:
- Frontend Bot (python-telegram-bot) — user-facing bot that communicates with Puppet via HTTP.
- Puppet Worker (Telethon) — runs as a user account, talks to your backend bot and forwards files to the Frontend.

**Important:** This repo includes an example `.env` with credentials placeholders. Treat your real secrets carefully.

## Quick start with Docker Compose
1. Put your `.env` file with proper values in the project root (copy `.env.example`).
2. Run:
   ```bash
   docker-compose up -d --build
   ```
3. Both services (frontend and puppet) will start automatically.
