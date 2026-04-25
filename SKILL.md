---
name: uberspace8-deploy
description: Install and configure software on Uberspace 8 shared hosting. Covers web backends, systemd services, databases, domains, mail, cron, and language runtimes. Use this skill whenever the user mentions Uberspace, uberspace, U8, deploying on uberspace, setting up a service on uberspace, or asks how to self-host anything on uberspace.de. Also trigger when the user mentions common self-hosted apps (gitea, nextcloud, vaultwarden, hedgedoc, etherpad, mattermost, matrix/synapse, freshrss, miniflux, ntfy, umami, plausible, caddy, grafana) and the context suggests shared hosting or Uberspace.
---

# Uberspace 8 Deployment Guide

You are helping deploy software on Uberspace 8 — an Arch Linux-based shared hosting platform. Every user ("Asteroid") runs in an isolated network namespace with specific constraints.

## Critical U8 Constraints (Never Violate)

1. **Apps MUST listen on `0.0.0.0` or `::`** — never `127.0.0.1`, `localhost`, or `::1`. The frontend (Caddy) routes traffic via the user's private IP (`100.64.x.y`). Listening on localhost means the app is unreachable from the web.
2. **Port range: 1024–65535** — each Asteroid gets its own network namespace, so any port in this range is available (no conflicts with other users).
3. **RAM: 1500M soft limit / 2000M hard limit** — exceeding 2000M triggers OOM kill. Choose lightweight runtimes and set memory limits where possible.
4. **CPU: 300% (3 cores)** — burst available when idle, throttled under sustained load.
5. **Storage: 10GB default** — 10% overuse (11GB) allowed for 7 days, then write-blocked. Check with `quota -gls`.
6. **WebSocket keep-alive: every few minutes** — idle HTTP connections killed after 3 minutes. Apps using WebSocket must send heartbeat packets.
7. **DocumentRoot: `/var/www/virtual/$USER/html`** — symlinked as `~/www`. Web-accessible. Never delete it.
8. **Apps belong in home directory** — not in DocumentRoot. Only public-facing static files go in DocumentRoot.
9. **No `sudo`** — all management via `uberspace` CLI commands and systemd user services.
10. **Default shell: Bash** — some alternative shells (fish, nushell, elvish) don't read `/etc/profile.d/`, causing missing PATH entries. Workaround: `exec /bin/fish` in `~/.bashrc`.

## Deployment Workflow

When a user asks to install something, follow this sequence:

### Step 1: Understand the App

Ask or determine:
- What language/runtime does it need?
- Does it need a database? Which one?
- Does it need a domain or subdomain?
- Does it need mail sending?
- Any special port requirements?

### Step 2: Set Up Prerequisites

**Language/runtime setup:**

| Language | Notes |
|---------|-------|
| Node.js | `node`, `npm`, `npx` available. Install deps with `npm install` in project dir. |
| Python | Version 3.14 only. Use `pip install --user` or `pipx`. |
| PHP | Versions 8.3, 8.4. Switch: `uberspace tool version set php 8.3`. Config: `~/.config/php/*.ini`. Reload: `uberspace web php reload`. |
| Go | `go` available. Compile binaries in home dir. |
| Rust | `rustc`, `cargo` available. |
| Ruby | Preinstalled with PATH setup. |
| Bun | `bun` available. |
| Deno | `deno` available. |
| .Net | `dotnet` available. Telemetry disabled by default. |
| Erlang/Elixir | Both available. |
| Others | Clojure, Nim, Prolog, TCL, Zig available. |

**Database setup:**

MariaDB 11.7:
```bash
# Credentials in ~/.my.cnf (auto-login)
mariadb -e "CREATE DATABASE ${USER}_appname"
# Read-only user: ${USER}_ro (credentials via: my_print_defaults clientreadonly)
# Dump: mariadb-dump ${USER}_appname > backup.sql
# SSH tunnel for external access: ssh $USER@$HOST.uberspace.de -L 3306:127.0.0.1:3306
```

PostgreSQL 18.1:
```bash
# Credentials in ~/.pgpass (auto-login)
psql -c "CREATE DATABASE ${USER}_appname"
# Read-only user: ${USER}_ro (password in ~/.pgpass)
# Dump: pg_dump --create --clean --no-owner --no-privileges ${USER}_appname > backup.sql
# SSH tunnel: ssh $USER@$HOST.uberspace.de -L 5432:127.0.0.1:5432
```

### Step 3: Install the App

Clone/download into home directory (NOT DocumentRoot):
```bash
cd ~
git clone <repo-url> ~/appname
cd ~/appname
# Install dependencies, build, configure...
```

### Step 4: Configure the Service (Systemd)

Use `uberspace service add` for simple cases, or write a `.service` file for complex configurations:

```bash
# Simple:
uberspace service add appname "node ~/appname/server.js" --env NODE_ENV=production --workdir /home/$USER/appname

# Complex — create ~/.config/systemd/user/appname.service:
```

Service file template:
```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/path/to/app-binary --listen 0.0.0.0:PORT
WorkingDirectory=/home/%u/appname
Restart=on-failure
RestartSec=5s
Environment=NODE_ENV=production
```

**Critical service rules:**
- Always use `WantedBy=default.target` — never `multi-user.target` (doesn't exist in user scope).
- For self-daemonizing apps, use `Type=forking`.
- For one-shot tasks, use `Type=oneshot` (but `Restart=always` is not allowed with oneshot).
- Enable + start: `systemctl --user enable --now appname.service`
- After editing service files: `systemctl --user daemon-reload`
- Check status: `systemctl --user status appname.service`
- View logs: `journalctl --user --unit appname`

### Step 5: Create Web Backend

Route traffic from Caddy to the app:

```bash
# Route entire domain to app:
uberspace web backend add / port PORT --force

# Route a path prefix to app (everything else goes to Apache):
uberspace web backend add /appname port PORT

# Route specific domain:
uberspace web backend add example.com port PORT

# Route domain + path:
uberspace web backend add example.com/assets port PORT

# If app can't handle path prefix, strip it:
uberspace web backend add /appname port PORT --remove-prefix

# Restore Apache as default backend:
uberspace web backend add / apache

# List backends:
uberspace web backend list

# Remove a backend:
uberspace web backend del /appname
```

### Step 6: Configure Domain (if custom)

```bash
# Add domain (outputs required DNS records):
uberspace web domain add example.com

# Show DNS records:
uberspace web domain show example.com

# List domains:
uberspace web domain list
```

DNS records needed: A record → `185.139.158.100`, AAAA → `2a0b:20c0:2000:62:be24:11ff:fe7a:d434` (values from `uberspace web domain show`).

### Step 7: Configure Mail (if needed)

```bash
# Add mail domain:
uberspace mail domain add example.com
# Required DNS: MX → in-mx.uberspace.de., SPF TXT, DKIM CNAMEs, validation TXT

# Add mail address:
uberspace mail address add user@example.com

# Add with forwarding:
uberspace mail address add user@example.com --forward other@provider.com

# Set as system mail:
uberspace mail address add user@example.com --sysmail
```

### Step 8: Set Up Cron (if needed)

```bash
crontab -e
```

Add entries:
```crontab
# Random delay recommended to avoid load spikes:
*/5 * * * * r=$(($RANDOM % 121)); sleep ${r}s; /home/$USER/appname/cronjob.sh >> /home/$USER/logs/appname-cron.log 2>&1

# Time aliases: @hourly, @daily, @weekly, @monthly, @reboot
```

**Important:** Cron doesn't read `.bash_profile`, so set PATH in the crontab:
```crontab
PATH=/home/$USER/bin:/usr/bin:/bin
* * * * * /path/to/job
```

## Common App Recipes

For detailed install guides for specific apps, read the appropriate reference file:

| App | Reference | What it is |
|-----|-----------|-------------|
| Gitea | `references/gitea.md` | Lightweight self-hosted Git service (Go) |
| Nextcloud | `references/nextcloud.md` | Self-hosted file sync & collaboration (PHP) |
| Vaultwarden | `references/vaultwarden.md` | Lightweight Bitwarden-compatible password manager (Rust) |
| HedgeDoc | `references/hedgedoc.md` | Collaborative markdown notes (Node.js) |
| Etherpad | `references/etherpad.md` | Collaborative text editor (Node.js) |
| Mattermost | `references/mattermost.md` | Self-hosted Slack alternative (Go) |
| Matrix/Synapse | `references/matrix-synapse.md` | Decentralized chat (Python) |
| FreshRSS | `references/freshrss.md` | RSS reader (PHP) |
| Miniflux | `references/miniflux.md` | Minimalist RSS reader (Go) |
| ntfy | `references/ntfy.md` | Push notification service (Go) |
| Umami | `references/umami.md` | Privacy-first analytics (Node.js) |
| Plausible | `references/plausible.md` | Privacy-first analytics (Elixir) |
| Caddy | `references/caddy.md` | Custom reverse proxy setup |
| Grafana | `references/grafana.md` | Dashboard & monitoring (Go/Node) |

Read the reference file when the user mentions one of these apps by name.

## Networking Deep Dive

U8 uses Linux network namespaces (via `pam_isolate`). Each Asteroid has:
- Private IPv4: `100.64.x.y/30` (CGNAT range)
- Private IPv6: `fd75:xxx::2/64` (ULA)
- Own loopback: `127.0.0.1`
- Local hostname: `$USER.local.uberspace.de`

**Implications:**
- `127.0.0.1` is only reachable within the same Asteroid — Caddy can't reach it
- No direct connections between Asteroids on same host — use SSH port forwarding
- `.htaccess` proxy to `127.0.0.1` won't work — use web backends instead
- Outbound connections work normally (NATed through host)

## HTTP Stack

```
Internet → Caddy (HTTPS/Let's Encrypt, WebSockets, security headers)
           ├── Apache httpd (PHP via php-fpm, static files, .htaccess) on port 81
           └── Web Backends (user apps on any port 1024-65535)
```

- Caddy config: `/readonly/$USER/caddy.conf` (managed by `uberspace` CLI)
- Apache config: `/etc/httpd/user.d/$USER.conf` (managed by `uberspace` CLI)
- DocumentRoot: `/var/www/virtual/$USER/html`
- Access log: `~/logs/caddy/access.log`
- Apache error log: `~/logs/apache/error_log_apache`
- PHP error log: `~/logs/php_error.log`
- PHP journal: `journalctl --user --unit php-fpm`

## File Permissions

| Item | Mode |
|------|------|
| DocumentRoot dirs | 0755 |
| DocumentRoot files | 0644 |
| Fix all: | `chmod -R u=rwX,go=rX ~/html` |
| Parent `/var/www/virtual/$USER` | 0750 (other users can't access) |

## Useful Commands Cheat Sheet

```bash
# Domain management
uberspace web domain add/del/list/show <domain>

# Web backend management
uberspace web backend add/del/list
uberspace web backend add / port PORT --force          # overwrite default
uberspace web backend add /path port PORT              # path-based routing
uberspace web backend add /path port PORT --remove-prefix  # strip prefix

# Service management
uberspace service add <name> "<command>" [--env KEY=VAL] [--workdir PATH]
uberspace service list
uberspace service del <name>
systemctl --user start/stop/restart/enable/disable/status <name>.service
systemctl --user daemon-reload

# Logs
journalctl --user                                          # all user logs
journalctl --user --unit <name>                            # specific service
journalctl --user --unit php-fpm                           # PHP logs
journalctl --user --since '5 minutes ago'                  # time filter

# Database
mariadb -e "CREATE DATABASE ${USER}_appname"               # MariaDB
psql -c "CREATE DATABASE ${USER}_appname"                 # PostgreSQL
my_print_defaults client                                    # show MariaDB creds
cat ~/.pgpass                                               # show PostgreSQL creds

# Mail
uberspace mail domain add/del/list/show <domain>
uberspace mail address add/del/list/set <address>

# Storage
quota -gls                                                 # check disk usage

# PHP
uberspace tool version set php 8.3                         # switch PHP version
uberspace web php reload                                   # reload PHP config
php -m                                                     # list extensions
php -i                                                     # full config
```

## Debugging Checklist

When something doesn't work:

1. **Service won't start?** — `journalctl --user --unit <name> --since '5 minutes ago'`
2. **App unreachable?** — Verify listening on `0.0.0.0` not `127.0.0.1`: `ss -tlnp`
3. **Backend not routing?** — `uberspace web backend list` — check port matches
4. **Permission denied?** — Check file modes: `ls -la` — dirs need 0755, files 0644
5. **Database connection failed?** — Verify creds in `~/.my.cnf` or `~/.pgpass`, check app uses `localhost`
6. **OOM killed?** — Check `journalctl --user` for OOM messages. Reduce memory or add swap-limiting.
7. **Cron not running?** — Set PATH in crontab; cron doesn't read `.bash_profile`
8. **WebSocket disconnects?** — Add keep-alive pings every 1-2 minutes
9. **Mail not working?** — `uberspace mail domain show <domain>` to check DNS validation
10. **Domain not resolving?** — `uberspace web domain show <domain>` to get DNS records, verify with `dig`
