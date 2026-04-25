# ntfy on Uberspace 8

Push notification service. Go binary.

## Install

```bash
wget -O ~/bin/ntfy https://github.com/binwiederhier/ntfy/releases/latest/download/ntfy-linux-amd64
chmod +x ~/bin/ntfy
mkdir -p ~/.config/ntfy
```

## Configuration

Create `~/.config/ntfy/server.yml`:

```yaml
listen-http: "0.0.0.0:8192"
base-url: "https://ntfy.example.com"
behind-proxy: true
cache-file: "/home/$USER/.cache/ntfy/cache.db"
attachment-cache-dir: "/home/$USER/.cache/ntfy/attachments"
auth-file: "/home/$USER/.config/ntfy/user.db"
auth-default-access: "deny-all"
```

**Critical:** `listen-http: "0.0.0.0:8192"` and `behind-proxy: true`.

## Service

Create `~/.config/systemd/user/ntfy.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/bin/ntfy serve --config /home/%u/.config/ntfy/server.yml
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now ntfy.service
```

## Web Backend

```bash
uberspace web domain add ntfy.example.com
uberspace web backend add ntfy.example.com port 8192 --force
```

## Notes

- WebSocket support built in — works through Caddy
- Very lightweight, well within RAM limits
- Enable auth (`auth-file` + `auth-default-access: deny-all`) for public-facing instances
