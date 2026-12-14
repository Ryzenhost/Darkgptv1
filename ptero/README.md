# ptero-js — Pterodactyl Panel (Node.js + Java Edition)

A fast, lightweight, single-process **Node.js + TypeScript** edition of **Pterodactyl Panel v1.15.2**. Designed for **Docker VPS hosts, non-systemd Linux containers, and low-spec servers** — with zero PHP, Nginx, Redis, or Wings setup required.

> **Based on:** [Pterodactyl Panel v1.15.2](https://pterodactyl.io) ([github.com/pterodactyl/panel](https://github.com/pterodactyl/panel))  
> **Created by:** **Jishnu (JTG STUDIO 2026)** · [YouTube](https://www.youtube.com/@JishnuTech69) · [Discord](https://discord.gg/VMFTDc3jDQ)

---

## Key Features

- **Single-Process & Lightweight** — Runs directly with Node.js + Express + WebSocket (`npm start` / PM2). No `systemd`, PHP, Redis, or nested Docker required.
- **Classic Pterodactyl UI** — Preserves the familiar v1.15.2 Client React Panel (Console, Files, Backups, Schedules, Startup, Users, Account) and AdminLTE Admin Panel.
- **Auto Java & Tuned Minecraft Performance** — Automatically manages Java **8, 11, 17, 21, 25, and 26**, applies **G1GC + fast-join network flags**, sets balanced `server.properties` defaults, and logs both `container@pterodactyl~` and `container@JTG STUDIO~` console banners.
- **Unlimited Large File Uploads (`.part` Resumable)** — Uploads large files part-by-part without `413` size limits. Dropped connections keep `.part` files in File Manager so you can resume anytime from the `...` menu (manual cancel cleans up automatically).
- **Unlimited (`0`) Resource Mode** — Set RAM, CPU, Disk, Backups, Databases, or Allocations to `0` for `Unlimited` (auto-omits `-Xmx` on launch).
- **SQLite or MySQL/MariaDB** — Works out-of-the-box with zero-config SQLite or scales with MySQL 8+ / MariaDB 10.6+.

---

## Quick Start

Run the interactive installer on Linux / Docker VPS:

```bash
git clone https://github.com/JishnuTheGamer/ptero-js
cd ptero-js
bash install.sh
```

The installer sets up **Node.js 22+**, **Temurin Java 21**, **PM2**, configures SQLite + `.env`, creates your Admin user, and starts the panel.

### Installer Shortcuts

| Command | Action |
|---|---|
| `bash install.sh` | Open interactive menu (Install, Update, Create Admin, Uninstall, Cloudflare PM2) |
| `bash install.sh cloudflare` | Install `cloudflared` and manage Cloudflare Tunnel via PM2 (Quick or Token) |
| `bash install.sh status` | Show panel, Node.js, Java, and PM2 status |
| `bash install.sh start` / `stop` / `restart` | Control the background PM2 service |
| `bash install.sh version` | Display installed version |

### Manual / Development Run

```bash
npm install
cp .env.example .env
npx tsx scripts/cli.ts seed
npm run dev
```

---

## Supported Software & Java

**Minecraft Software**

| Software | Upstream Source |
|---|---|
| **Paper** & **Folia** | PaperMC API (SHA-256 verified) |
| **Purpur** | PurpurMC API (MD5 verified) |
| **Vanilla** | Mojang Manifest (SHA-1 verified) |
| **Fabric** | Fabric Meta API |
| **Forge** & **NeoForge** | Official `--installServer` |
| **Spigot** | Official `BuildTools.jar` |

**Java Version Mapping**

| Minecraft Version | Java Runtime |
|---|---|
| `1.20.5 – 1.21+` / `26.x` | Java 21 / 25 / 26 |
| `1.18 – 1.20.4` | Java 17 |
| `1.17.x` | Java 16+ |
| `1.8 – 1.16.5` | Java 8 / 11 |

---

## CLI Commands

```bash
npx tsx scripts/cli.ts migrate                               # Run DB migrations
npx tsx scripts/cli.ts seed                                  # Seed default nests, eggs & node
npx tsx scripts/cli.ts create-admin <email> <user> <pass>    # Create or update admin user
npx tsx scripts/cli.ts java-check                            # List detected Java runtimes
npx tsx scripts/cli.ts java-install <8|11|17|21|25>          # Download Temurin Java runtime
npx tsx scripts/cli.ts db-backup                             # Export SQL database backup
npx tsx scripts/cli.ts db-restore <path-to-sql>              # Restore database backup
```

---

## Project Structure

```text
├── backend/     # Express APIs, WebSocket console, SQLite/MySQL DB, Java & file engine
├── frontend/    # Pterodactyl v1.15.2 React SPA & AdminLTE static assets
├── scripts/     # Admin, DB, and Java CLI utilities
├── docs/        # Additional guides (MIGRATION.md, TESTING.md)
├── server.ts    # Main application entry point
└── install.sh   # Interactive Linux/VPS installer & updater
```

More docs: [Migration Guide](docs/MIGRATION.md) · [Testing Guide](docs/TESTING.md)

---

## License & Credits

- Licensed under the **[MIT License](LICENSE)**.
- Built on **[Pterodactyl Panel v1.15.2](https://pterodactyl.io)** (Copyright © 2015–2021 Dane Everitt and contributors).
- **Node.js + Java Edition** by **Jishnu (JTG STUDIO 2026)** — [YouTube](https://www.youtube.com/@JishnuTech69) · [Discord](https://discord.gg/VMFTDc3jDQ)



## Discord Bot Hosting (Python and Node.js)

This build adds a **Discord Bots** nest with two eggs:

- **Node.js Discord Bot**: upload `index.js` (or change the `BOT_FILE` startup variable) and `package.json`.
- **Python Discord Bot**: upload `main.py` (or change `BOT_FILE`) and `requirements.txt`.

Create a server from **Admin → Servers → Create Server**, choose the **Discord Bots** nest and the desired runtime egg. Bot servers do not require a port allocation. Upload the bot files with File Manager, then start the server. During installation, the panel runs `npm install --omit=dev` when `package.json` exists, or installs Python dependencies from `requirements.txt` into the server's `.python-packages` folder. Console output, start/stop/restart, logs and file management use the existing server interface.

**Host prerequisites:** install Node.js + npm for Node.js bots, and Python 3 + pip for Python bots on the machine running this panel. These bot runtimes are spawned as local host processes by this project; this implementation does not add Docker/container isolation. Do not expose this panel to untrusted users on a shared host without adding OS/container-level isolation and resource enforcement.

## Egg import and Discord bot runtimes

- Open **Admin → Nests** to import an exported Pterodactyl Egg `.json` file (maximum 5 MB).
- Choose an existing Nest name or enter a new Nest name before importing.
- On **Admin → Create Server**, choose the Nest first. The Egg list is filtered to that Nest.
- The built-in **Discord Bots** Nest is seeded with **Node.js Discord Bot** and **Python Discord Bot** Eggs. Select that Nest when creating a bot server.
- Node.js bots use `index.js` by default and install dependencies from `package.json` with npm. Python bots use `main.py` by default and install dependencies from `requirements.txt` with pip.
- Upload the bot files in the server File Manager. Set the Egg variable `BOT_FILE` if your entry filename is different.
- Python and Node.js bot processes run directly under the panel host account in this build; they are not isolated in Docker containers. Only import Egg files from sources you trust. Imported Egg installation scripts are stored as metadata; this panel does not execute arbitrary Pterodactyl installation scripts.
