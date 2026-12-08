<div align="center">

<img src="docs/logo.svg" width="88" alt="Local Dev Hub logo">

# Local Dev Hub

**You write the code. The hub runs the local servers.**

A free Windows app that runs every local project and database for you. It finds the apps you just built,
keeps them filed on their own ports, and lets your AI tools drive it. Everything runs on your PC, from official builds only.

[**Download for Windows**](https://github.com/alimahy/Local-Dev-Hub-ldh-/releases/latest) · [Website](https://alimahy.github.io/Local-Dev-Hub-ldh-/) · [Changelog](CHANGELOG.md)

<a href="https://alimahy.github.io/Local-Dev-Hub-ldh-/"><img src="docs/img/dashboard-grid.png" alt="The Local Dev Hub dashboard with running PHP, Node and Python projects and three apps found on this PC"></a>

</div>

## Watch it in 30 seconds

<a href="https://alimahy.github.io/Local-Dev-Hub-ldh-/#video"><img src="docs/video/poster.jpg" alt="Play the 30-second video: You write the code. The hub runs the servers." width="720"></a>

## Download

Windows 10 or 11, 64-bit. Get the files from the [latest release](https://github.com/alimahy/Local-Dev-Hub-ldh-/releases/latest).

| File | What it is |
|---|---|
| `Local-Dev-Hub-Setup-x.y.z.exe` | **The installer (recommended).** Includes PHP, MariaDB, phpMyAdmin and Adminer. Adds the `ldh` command and updates itself. |
| `Local-Dev-Hub-Portable-x.y.z.exe` | One file, no install. It does not add the `ldh` command or connect AI apps. |
| `Local-Dev-Hub-Phone-x.y.z.apk` | Optional Android viewer (Android 8 or newer). A preview build that you install by hand. |
| `latest.yml` | The installer's SHA-512. The app uses it to verify updates. |

**Windows may show "Windows protected your PC".** The installer is not code-signed yet. Choose **More info → Run anyway**.

After the first install the app updates itself: it checks this repository's releases shortly after launch and twice a day,
and runs a new installer only after its SHA-512 matches `latest.yml`.

## What it does

### You work freely, and it finds your new apps

Build wherever you like. The hub lists app folders it has not seen yet under **Found on this PC**: the ones you built with
Claude Code, Codex, Cursor, VS Code, Windsurf, Antigravity, Kiro or Trae, and anything in your workspace folder.
Press play and the app is added, given a port and started. The hub only reads; nothing changes until you click.
A server you started in a terminal shows up too, and can be saved as a project on the port it already uses.

![List view with running projects and apps that are not added yet](docs/img/dashboard-list.png)

### Everything filed and organized

- **One saved port per project**, never shared with another project, a database or a program that already holds it.
- **Eight runtimes, detected from the folder:** PHP and static HTML, Laravel, Node.js, Python, .NET, Ruby, Go and Deno, or any command you type.
- **Click a project to see what it is:** description, stack, address, start command, version and git branch, read without running anything.
- **Projects cannot get lost.** Remove can be undone, the project list is backed up daily, and a moved folder is found and offered for relinking. Your files are never touched.
- **Warnings before things break:** missing folders, risky locations such as Temp or Downloads, and busy ports, each with a one-click fix.

![The details panel for one project](docs/img/details.png)

### Databases without the setup

| Engine | How you get it | Admin tool |
|---|---|---|
| MariaDB (MySQL-compatible) | Included. Starts by itself with PHP projects. | phpMyAdmin (included) |
| PostgreSQL | One-click install | Adminer (included) |
| MongoDB | One-click install | MongoDB Compass (link) |
| SQLite | Built in, no server | Adminer (included) |

Each engine shows its connection string, ready to copy. Every engine listens on this PC only and has no password: they are for development.

![The Databases page](docs/img/databases.png)

### Any AI can call it, and you stay in control

Connect an AI app from **Settings → Integrations** with one click. It can then list your projects, start and stop them, read their
error logs, add a folder and work with your databases, through 18 tools (a built-in MCP server).

One-click connection for Claude Desktop, Claude Code, Codex, VS Code, Cursor, Google Antigravity, Qwen Code, Gemini CLI and Windsurf.
Any agent that can run a shell command can use the `ldh` command instead:

```bash
ldh status                          # hub, projects, databases, tools
ldh add .                           # serve the current folder
ldh start mysite                    # name, part of a name, id or folder; returns when it is serving
ldh logs mysite --tail 50
ldh restart mysite
ldh db start postgres               # mariadb, postgres, mongodb
ldh mysql import dump.sql           # database name is read from the dump, or use --db NAME
ldh mysql export mydb backup.sql    # never overwrites unless --overwrite
ldh projects --json                 # machine-readable, for scripts and AI agents
```

- **It stays on your PC.** The connection is a Windows named pipe that only your own account can write to. There is no cloud service and no account.
- **An AI cannot drop a database.** That exists only in `ldh`, and you must repeat the database name to confirm.
- **An AI cannot make the hub run a command of its own.** It can only start projects with the commands the hub detected.
- One switch in Settings turns all outside access off.

### Official builds only, checked before they run

The hub downloads from a fixed list of hosts and refuses any other address, including a redirect to one.
Updates install next to the version you have, so a failed update leaves the working one in place.

| What | Where it comes from | How it is checked |
|---|---|---|
| Local Dev Hub | This repository's releases | SHA-512; an installer that cannot be verified is never run |
| PHP 8.1 – 8.5 | Official Windows builds from php.net | SHA-256 |
| MariaDB | mariadb.org downloads and archive | SHA-256 |
| phpMyAdmin | phpmyadmin.net | SHA-256 |
| PostgreSQL | Official server binaries, as packaged by zonky on Maven Central | SHA-256 |
| MongoDB | MongoDB Community Server from mongodb.org | CRC-32 of the unpacked file |
| Composer | getcomposer.org | SHA-256 |
| Node, Python, .NET, Ruby, Go, Deno | Installed for you with winget | By winget |

**Settings → Updates & versions** shows the version you have and the latest one for each of them, with a one-click update.
There is no telemetry: the hub contacts these hosts for updates and nothing else.

### It finds what is running around you

- **Network finder.** Web apps on other machines on your Wi-Fi or LAN (a teammate's dev server, a NAS, a VM, a router page), each with its title and icon. It is gentle by design: every 15 minutes it checks only devices your PC already knows, and a full sweep runs only when you press **Scan now**.
- **Detected servers.** Servers started outside the hub (a terminal, XAMPP, Python) appear on their own, with a notification.
- **Remote servers and VPS.** Keep your hosted sites next to the local ones, with status and response time checked every two minutes. The hub can list servers already set up on this PC and scan one over SSH for the sites it hosts.
- **Deploy over SSH**, keeping the previous version as a backup, with a dry run first and one-click rollback.

### Optional: a viewer on your Android phone

Turn on **Settings → Integrations → Phone access**, install the APK and pair with a QR code. A phone on the same Wi-Fi then shows
your projects, starts and stops them, follows their logs and opens the running sites. It is off by default, only paired phones can
connect, and a phone can never add, remove or edit a project, run a command or touch a database. Without the app, the same screens
open in the phone's browser. Traffic is plain HTTP, so use it on Wi-Fi you trust.

### Also inside

- Several PHP versions side by side, one pinned per project, with Composer set up for you.
- A first-run wizard that installs the languages and databases you pick.
- GitHub sign-in: clone a repo straight into a running project, then commit, pull, push and publish.
- A local HTTP API on this PC only, `localdevhub://` links and an optional "Open with Local Dev Hub" entry in File Explorer.
- Lives in the tray: close the window and your servers keep running. MariaDB is shut down cleanly when you quit and when Windows shuts down.
- A readable log of every start, stop, failure and fix, in `%APPDATA%\Local Dev Hub\logs`.

## Good to know

- **It is a development tool.** The databases have no password and listen on this PC only. Do not use it to host a public site.
- **Your data stays in** `%APPDATA%\Local Dev Hub` (project list, settings, databases). Uninstalling the app does not delete your project folders.
- **Found a problem?** [Open an issue](https://github.com/alimahy/Local-Dev-Hub-ldh-/issues) and attach `%APPDATA%\Local Dev Hub\logs\main.log`.

## Licence

Local Dev Hub is **freeware**: free to use for personal and commercial work, and **not open source**. The source code is not
published. See [LICENSE.txt](LICENSE.txt).

It runs, includes or downloads software from other authors, each under its own licence:
[PHP](https://www.php.net/license/), [MariaDB](https://mariadb.com/kb/en/mariadb-licenses/),
[phpMyAdmin](https://www.phpmyadmin.net/license/), [Adminer](https://www.adminer.org/),
[PostgreSQL](https://www.postgresql.org/about/licence/), [MongoDB](https://www.mongodb.com/legal/licensing/community-edition),
[Composer](https://getcomposer.org/) and [Electron](https://www.electronjs.org/).

© 2026 Cycle Creative Solutions
