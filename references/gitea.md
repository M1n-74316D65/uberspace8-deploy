# Gitea on Uberspace 8

Lightweight self-hosted Git service written in Go.

## Install

```bash
# Download latest binary
wget -O ~/bin/gitea https://dl.gitea.io/gitea/latest/gitea-linux-amd64
chmod +x ~/bin/gitea

# Create directories
mkdir -p ~/gitea/{custom,data,log}
```

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_gitea"
```

## Service

Create `~/.config/systemd/user/gitea.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/bin/gitea web --port 3000
WorkingDirectory=/home/%u/gitea
Environment=GITEA_WORK_DIR=/home/%u/gitea
Environment=HOME=/home/%u
Restart=on-failure
RestartSec=5s
```

**Note:** Gitea defaults to listening on `:3000` which is `0.0.0.0:3000` — correct for U8.

```bash
systemctl --user daemon-reload
systemctl --user enable --now gitea.service
```

## Web Backend

```bash
# Option A: Subdomain (recommended)
uberspace web domain add git.example.com
uberspace web backend add git.example.com port 3000 --force

# Option B: Path-based
uberspace web backend add /git port 3000 --remove-prefix
```

## First-Run Setup

Visit `https://git.example.com` (or `https://$USER.uber.space/git`). In the installer:
- Database: MySQL/MariaDB, host `localhost`, database `${USER}_gitea`, user `${USER}`, password from `~/.my.cnf`
- Domain: `git.example.com`
- Root URL: `https://git.example.com/`
- SSH port: Use default (22) — Gitea uses the system SSH, not its own

## Notes

- Repository SSH cloning works out of the box via the host's SSH server
- For custom SSH port on Gitea, configure `SSH_PORT` in app.ini but keep using port 22 for actual access
- Config file: `~/gitea/custom/conf/app.ini`
