# Etherpad on Uberspace 8

Collaborative text editor. Node.js-based.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_etherpad"
```

## Install

```bash
cd ~
git clone https://github.com/ether/etherpad-lite.git
cd etherpad-lite
bin/run.sh
# First run creates settings.json — kill after it starts, then configure
```

## Configuration

Edit `~/etherpad-lite/settings.json`:

```json
{
  "ip": "0.0.0.0",
  "port": 9001,
  "dbType": "mysql",
  "dbSettings": {
    "host": "localhost",
    "database": "${USER}_etherpad",
    "user": "${USER}",
    "password": "PASSWORD_FROM_MY_CNF"
  }
}
```

**Critical:** `"ip": "0.0.0.0"` — not `"127.0.0.1"`.

## Service

Create `~/.config/systemd/user/etherpad.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/etherpad-lite/bin/run.sh
WorkingDirectory=/home/%u/etherpad-lite
Environment=NODE_ENV=production
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now etherpad.service
```

## Web Backend

```bash
# Path-based routing (common for Etherpad):
uberspace web backend add /etherpad port 9001

# Or subdomain:
uberspace web domain add pad.example.com
uberspace web backend add pad.example.com port 9001 --force
```

If using path-based, add `--remove-prefix` if Etherpad doesn't handle the prefix itself.

## Notes

- WebSocket real-time editing works through Caddy automatically
- Etherpad can be memory-intensive with many active pads — monitor with `journalctl --user`
