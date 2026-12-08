# Changelog

All notable changes to Local Dev Hub. Versions follow [Semantic Versioning](https://semver.org).
Installers are published as GitHub Releases; the app checks the release channel set in
**Settings → Updates & versions**.

## 1.2.7

The first public release.

### Fixed
- **MariaDB is shut down cleanly when Windows shuts down, restarts or signs out.** Only
  **Quit** in the tray menu used to stop it properly; a Windows shutdown ended it mid-write,
  and the next start had to run crash recovery. The hub now asks MariaDB to stop the moment
  Windows announces the shutdown, and records the result in `logs\main.log` and
  `logs\mariadb.log`.

### Updates
- **App updates work out of the box.** The hub checks the official releases at
  `github.com/alimahy/Local-Dev-Hub-ldh-` with nothing to set up. The "App release channel"
  setting is now only for people who publish their own builds. As before, an installer is
  run only after its SHA-512 matches the release's checksum file.

### Licence
- Local Dev Hub is **freeware**: free to use, for personal and commercial work, and not
  open source. The terms are in `LICENSE.txt`. The software it bundles or downloads (PHP,
  MariaDB, phpMyAdmin, Adminer, PostgreSQL, MongoDB) stays under its own licences.

## 1.2.6

A fix release, from reading two months of the installed app's own log.

### Fixed
- **MariaDB updates work again.** MariaDB's download address hands out the nearest mirror, and
  the app refuses hosts it does not know, so every update ended in "redirected to an unexpected
  host". The update now falls back to MariaDB's own archive, checked against the same SHA-256.
- **A failed MariaDB update no longer leaves the database stopped**, and the message says that
  the version you have was not changed.
- **Installing MongoDB no longer freezes the window.** The 160 MB `mongod.exe` is unpacked to
  disk as it downloads instead of in one step at the end, and finding the release takes under
  a second instead of twenty.
- **One dropped connection no longer fails an install.** Each part of the MongoDB download is
  retried, a download that has stalled is stopped with a clear message instead of hanging for
  ever, and a server that never answers times out after 30 seconds.
- **A failed engine update no longer removes the engine.** PostgreSQL and MongoDB updates are
  built next to the working copy and swapped in only when complete. A failed update is also
  reported as failed; it used to be announced as "updated".
- The MongoDB card said "30 MB download · 78 MB installed". It is 50 MB and 160 MB.

### Updates & versions
- **Install from the list.** A database that is not installed now has an Install button on its
  row (it used to say "NOT INSTALLED" with nothing to click). The row follows the install as
  it happens and shows the version afterwards without a new check.
- **The red error can be closed.** It used to stay above the list until the next action, where
  it read as the cause of whatever was below it.

### Logs
- **Database installs and failures are written to `logs\main.log`**: installs, failed installs,
  an engine that would not start or stopped by itself. The message on the card was all there
  was, and it was gone when the app closed.
- **MariaDB's own output is kept** in `logs\mariadb.log` (1 MB, one previous file). MariaDB
  had not written an error log since the day its data folder was created, so a hang left
  nothing to read. An unexpected stop is also noted in `main.log`.
- Windows shutting down or restarting is logged as one line, no longer as a dozen "child
  process gone" warnings that looked like crashes.

## 1.2.5

### New: Android app and phone access
- **Phone access** (Settings → Integrations, off by default). A paired phone on the same
  Wi-Fi sees your projects, starts, stops and restarts them, reads the same details panel
  as the desktop app, follows the live log and opens the running sites.
- **Pairing with a QR code or a 6-digit code.** "Pair a phone" shows both; they work once,
  for five minutes. Scan the QR in the app, or with the phone's camera. Paired phones are
  listed in Settings and can be removed one by one, and a removed phone is cut off at once.
- **The app checks it is talking to your PC** before it uses its saved pairing, so another
  device on the Wi-Fi cannot pose as your hub.
- **Sites open on the phone.** Each running project gets its own address on the PC's network
  address, reachable only by paired phones. Projects keep listening on localhost only.
- **A phone can never add, remove or edit a project**, run a command or touch a database.
- **Android app** (Android 8 or newer), as an APK on the releases page. It finds the hub on the Wi-Fi by
  itself, and finds it again when the PC's address changes.

### Connecting AI apps
- **Three states instead of two.** An app now shows Connected, Needs repair or Not connected.
  Needs repair means its saved entry points at a copy of Local Dev Hub that is gone or
  elsewhere; one click on Repair fixes it.
- **Test connection.** Starts the connection the way an AI app does and makes a real call
  into the hub, so "working" is checked rather than assumed.
- **Codex** can be connected (its entry is written in the same form Codex uses for its own
  servers; not yet confirmed inside Codex itself). Apps found on this PC are listed first,
  with Connect all.
- Each connected app shows its next step (usually: restart the app). The page warns when the
  local API is off, and the portable version no longer writes a path that stops working.

### Settings
- A list of sections on the left, a search box, and one card per section. Rarely needed
  details (bundled runtime locations, discovery addresses) are folded away.
- The network-scan description now says what it does: a check of known devices every
  15 minutes, not a sweep every 2.

### Fixed
- A second copy of the hub started with its API off no longer clears the running hub's
  API address from the registry.

## 1.2.4

### New: click an app to see what it is
- **Details sidebar.** Click any app on the dashboard, including ones under "Found on this
  PC", and a panel opens on the right with a description of what the app does, what it is
  built with, its settings (address, port, type, start command, folder) and its details
  (version, git branch, the commands it defines, the settings it expects).
- **Nothing is run to work this out.** The hub reads a few small files in the folder:
  package.json, composer.json, the README, CLAUDE.md or AGENTS.md, the page title and
  description, requirements.txt and .env.example (variable names only, never values).
- Start, Stop, Open, Edit, Folder, VS Code, Terminal, Logs and Remove are in the panel. For a
  found app the panel offers Add & start, Add only and Hide.
- Clicking a running app's tile now opens this panel instead of the browser; use Open in the
  panel, or the address in list view. Esc or a second click closes it.

## 1.2.3

### Its own logo, and an icon Windows shows correctly
- **New logo: the Pinwheel.** One hub with three linked nodes, in the title bar, About, the
  setup wizard, the installer, the taskbar and the tray. The old "c" badge and the
  "cycle™ dev tools" footer are gone: Local Dev Hub is its own app.
- **Fixed: the taskbar showing the Electron icon.** Two causes. Running the app from its
  source left an "Electron" shortcut in the Start menu with the same taskbar identity as the
  installed app, so Windows sometimes took its icon; source runs now use their own identity.
  And the icon file stored every size as PNG, which Windows can mishandle; it is now BMP at
  all nine sizes (16 to 256 px), with heavier lines at small sizes. The window also names its
  icon file to Windows directly.
- **The tray icon shows a green dot while any project is running.**
- A running project's tile is outlined in green.

## 1.2.2

### Your projects can't get lost any more
- **Remove is now undoable.** Removing a project takes it off the dashboard and keeps it under
  **Settings → Removed projects**, with its name, port and start command. **Restore** brings it
  back in one click; deleting it for good is a separate, two-click action. Adding a removed
  project's folder again also restores it. Files were never touched, and still aren't.
- **Daily backup of the project list.** On the first start of each day `projects.db` is copied
  to `%APPDATA%\Local Dev Hub\backups` (the newest 10 are kept).
- **Moved folders are found for you.** When a project's folder goes missing, the hub looks for
  a folder with the same name near your other projects. If exactly one matches, the "!" badge
  offers **Use that folder**. Nothing is relinked without your click.
- **A missing workspace folder is called out** on the dashboard instead of being silently
  recreated at its old location by "Move to workspace" or a GitHub clone.

### New: apps found on this PC
- The dashboard lists app folders that aren't in the hub yet under **Found on this PC**:
  folders you built with Claude Code, Codex, Cursor, VS Code, Windsurf, Antigravity, Kiro or
  Trae, and folders in your workspace. Press play to add one and start it, or hide it.
- It is read-only and light: about 0.2 s every 10 minutes, no drive-wide search. Turn it off
  in **Settings → Auto-detect → Find apps on this PC**.

### A log that says what happened
- `main.log` now records each project starting, running, stopping and failing (with the reason
  and its last output), folders going missing and coming back, and every add, remove, restore
  and relink.
- A message repeated within a minute is written once with a count, instead of dozens of times.

## 1.2.1

### The hub identifies itself in your environment variables
- On every start the installed app writes four user environment variables, so terminals,
  scripts and AI agents can find it with no setup: `LOCALDEVHUB_HOME` (install folder),
  `LOCALDEVHUB_VERSION`, `LOCALDEVHUB_CLI` (full path to `ldh.cmd`) and `LOCALDEVHUB_PIPE`
  (the named pipe). They follow an update or a moved install, and uninstalling removes them.
- **The `ldh` command is on PATH by default** in the installed version. Turning off
  **Settings → Integrations → Add the ldh command to PATH** is still respected.
- Neither applies to the portable build, which runs from a temporary folder.

## 1.2.0

### New: the `ldh` command, and a faster channel for AI apps
- **`ldh` command line.** Control the hub from any terminal: `ldh status`, `ldh start mysite`
  (waits until it's serving), `ldh logs mysite`, `ldh add .`, `ldh db start postgres`,
  `ldh mysql import dump.sql`, `ldh mysql export mydb backup.sql` and more. `--json` gives
  machine-readable output, so AI coding agents that run shell commands (Codex, Claude Code,
  Gemini CLI…) can use it directly. Turn on **Settings → Integrations → Add the ldh command
  to PATH**. It needs no Node.js install.
- **Named pipe instead of a token.** The CLI and the MCP server now talk to the hub over a
  Windows named pipe that only your Windows account can write to: no network port and no
  token file. The HTTP API is still there for other tools, and it gained `POST /api/call`
  with the same actions.
- **More for AI apps (MCP):** restart a project, MariaDB database list/create/import/export,
  and a database admin URL. Projects can be named instead of numbered, and starting a project
  now waits until it is actually serving and reports why if it fails. Dropping a database is
  deliberately left out of the MCP tools. It's only possible from `ldh`, by repeating the
  database name to confirm.

### Fixes
- **"MariaDB failed to start" now says why.** When another MySQL/MariaDB server already holds
  port 3306, the message says so instead of a bare "MySQL failed to start."
- An interrupted SQL import (mysql exiting early, an unreadable file) is reported as an error
  instead of raising an internal exception.
- PostgreSQL and MongoDB no longer sit on "starting" forever if their program fails to launch.
- **Restarting a PHP site no longer leaves a "ghost" server.** Changing a running site's
  settings (or any quick stop → start) could mark it as stopped while the old PHP process kept
  serving the port, and Stop could no longer reach it. The old process now only cleans up its own
  entry.
- PHP sites, MariaDB, phpMyAdmin and Adminer now report an error if their program fails to
  launch, instead of staying on "running"/"starting" with nothing behind them. Adminer no longer
  claims to be running when it never started.
- "Open terminal" and "Open in VS Code" no longer raise an internal error when the launch fails.

## 1.1.2

### Fixed
- **Network discovery no longer disturbs your Wi-Fi.** The background scan used to try every
  address on every private subnet — including virtual ones from WSL/Hyper-V — across 28 ports,
  256 connections at a time, every 2 minutes: around 427,000 connections an hour, enough to fill
  a home router's connection table and drop the Wi-Fi. It now checks only devices your PC
  already knows about, 16 connections at a time, every 15 minutes (about 224 an hour). The full
  sweep still exists behind **Scan now**, on a short port list and skipping virtual adapters.

## 1.1.1 — security & robustness pass

A full audit of the app, the local API, the MCP server, the update/download paths and the new
VPS deploy feature. Nothing below was ever exploited in the wild; these close the gaps found.

### Security
- The window now refuses to navigate anywhere but its own page, and `window.open` opens in the
  browser instead of a child window that would inherit full app access.
- "Open link" accepts only http/https/mailto, and "Open folder" only an actual folder, so neither
  can launch a program.
- Cloning accepts only `https://` or `git@` URLs (a `--upload-pack=…` or `ext::` URL could run a
  command).
- Deploy: the SSH target is validated, backup paths are checked before use, and system trees like
  `/etc/nginx`, `/usr/bin`, `/var/lib` and `/root` are refused — not just `/etc` and `/usr`.
- The post-deploy command is sent base64-encoded, so quotes or newlines in it cannot alter the
  deploy script; a command that fails no longer reports the whole deploy as failed.
- A failed folder swap now puts the previous version back instead of leaving the site missing.
- Downloads: an empty or unreadable checksum is now an error instead of silently skipping
  verification, downloads and redirects are restricted to the official hosts, and the app
  installer is never launched without a verified checksum.
- The local API and the MCP server no longer accept a custom start command, so another program
  cannot make the hub run an arbitrary command unattended.
- The MCP server only ever sends its token to the loopback API, and tool calls time out instead
  of hanging forever.

### Fixes
- MariaDB shutdown always completes, so quitting can no longer hang.
- Health checks no longer pile up on a busy machine.
- Editing an AI client's `mcp.json` no longer alters text inside strings, and a config with an
  unexpected shape is left untouched instead of being corrupted.
- An HTTPS site with a bad certificate is reported as a problem rather than "ok" (the
  certificate-skipping reader is now used only for devices on your own network).
- Two deploys in the same second no longer collide over one backup name.
- Long deploy logs render quickly, and remote page titles are capped.

## 1.1.0

### Projects & languages
- Node.js, Python, .NET, Laravel, Ruby, Go, Deno and custom-command projects alongside PHP. The language is detected from the folder.
- **Multiple PHP versions:** install any official Windows build (8.1–8.5) side by side and pick one per project.
- **First-run setup wizard:** choose languages, databases and features. Missing languages install through winget, and Composer from getcomposer.org.
- Projects in a language that isn't installed show an **Install** fix.

### Databases
- PostgreSQL 18 and MongoDB 8.0 install on demand from official sources (checksum-verified); SQLite is built in.
- Bundled Adminer, with one-click sign-in to PostgreSQL and SQLite.
- The PHP drivers `pgsql`, `pdo_pgsql` and `sqlite3` are enabled.

### Dashboard
- Site favicons in the list and in a new icon grid view.
- Auto-detects web servers started outside the app, with a notification when one appears.
- **Save a detected server as a project** — it keeps the port it's on, its runtime and command are filled in from the folder, and you can optionally stop it and run it from the hub straight away.
- Finds web apps on other machines on the local network.
- Health badges for moved or deleted folders, risky locations (Temp, Downloads, USB, network drives) and port conflicts, with one-click fixes.
- Saved, conflict-free ports. Reserved ports (MySQL, phpMyAdmin, Adminer, databases, the API) are never given to projects.

### Remote servers (VPS)
- A **Remote** page and a dashboard section for your hosted sites: status, HTTP code, response time, page title and favicon, re-checked every 2 minutes.
- **Detect servers already defined on Windows** — SSH config and known hosts, PuTTY, WinSCP, FileZilla, Remote Desktop history and the hosts file (ad-blocking entries and code-hosting hosts are filtered out).
- **Scan over SSH** asks a server which sites it hosts (nginx/Apache/Caddy vhosts and published Docker ports) using the SSH keys already on this PC — read-only commands, no passwords stored.

### Deploying
- **Update a site from a local project:** files are uploaded to a temporary folder, then swapped in, keeping the previous version as a timestamped backup on the server (last 3 kept). Optional post-deploy command, a dry run that shows exactly what will happen, live output, and one-click rollback to any backup.
- **Remove a site from the server:** moves it to a timestamped folder by default; permanent deletion needs typing the site name. Remote paths must be absolute and at least two levels deep, and system folders are refused.

### Connections
- **Built-in MCP server:** Claude Desktop, Claude Code, VS Code, Cursor, Google Antigravity, Qwen Code, Gemini CLI and Windsurf can list, start, stop and debug your local sites and databases. One-click connect on the new Connect page; Ollama is detected.
- Local REST API with a discovery manifest (`~/.localdevhub/hub.json`), `localdevhub://` links, and an "Open with Local Dev Hub" Explorer menu.
- GitHub sign-in (GitHub App device flow or token), clone-and-run, commit and push, pull, and publish.

### Updates & reliability
- **Updates & versions panel:** app updates from GitHub Releases (sha512-verified installer), PHP patch releases, MariaDB patch releases (data kept, system tables upgraded), phpMyAdmin, Adminer and database engines. Checks run in the background with notifications.
- Rotating diagnostics log (`%APPDATA%\Local Dev Hub\logs\main.log`) and crash/error capture.
- Faster: coalesced state updates, cached settings, one shared port scan, no redundant redraws.
- New app icon in the brand gold.

## 1.0.0
- First release: PHP projects on `php -S` with auto-assigned ports, bundled MariaDB and phpMyAdmin, SQL import, system tray, and a demo project.
