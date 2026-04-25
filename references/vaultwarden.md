# Vaultwarden on Uberspace 8

Lightweight Bitwarden-compatible password manager written in Rust.

## Install

```bash
# Download latest release
wget -O ~/bin/vaultwarden https://github.com/dani-garcia/vaultwarden/releases/latest/download/vaultwarden-linux-amd64
chmod +x ~/bin/vaultwarden

# Create data directory
mkdir -p ~/vaultwarden/data
```

## Database

SQLite is the default and sufficient for single-user. For MariaDB:

```bash
mariadb -e "CREATE DATABASE ${USER}_vaultwarden"
```

## Service

Create `~/.config/systemd/user/vaultwarden.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/bin/vaultwarden --port 8080
WorkingDirectory=/home/%u/vaultwarden
Environment=DATA_FOLDER=/home/%u/vaultwarden/data
Environment=ROCKET_ADDRESS=0.0.0.0
Environment=ROCKET_PORT=8080
Environment=DOMAIN=https://vault.example.com
Environment=WEBSOCKET_ENABLED=true
Restart=on-failure
RestartSec=5s
```

**Critical:** `ROCKET_ADDRESS=0.0.0.0` — must not be localhost.

```bash
systemctl --user daemon-reload
systemctl --user enable --now vaultwarden.service
```

## Web Backend

```bash
uberspace web domain add vault.example.com
uberspace web backend add vault.example.com port 8080 --force
```

## Admin Panel

Set admin token:
```ini
Environment=ADMIN_TOKEN=your-secure-random-token
```

Access at `https://vault.example.com/admin`.

## Notes

- WebSocket notifications require `WEBSOCKET_ENABLED=true` — U8's Caddy passes WebSocket automatically
- Back up `~/vaultwarden/data/` regularly (contains all vault data)
- Use the official Bitwarden clients — they're compatible
