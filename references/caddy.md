# Custom Caddy on Uberspace 8

Using Caddy as your own reverse proxy or web server (instead of the managed Caddy frontend).

## Note

U8 already uses Caddy as its frontend. Running another Caddy instance means you're running Caddy behind Caddy. This is fine for most use cases — just be aware of the double proxy.

## Install

```bash
# Download Caddy binary
wget -O ~/bin/caddy https://github.com/caddyserver/caddy/releases/latest/download/caddy-linux-amd64
chmod +x ~/bin/caddy
```

## Caddyfile

Create `~/Caddyfile`:

```
:12345 {
  respond "Hello from my custom Caddy!"
}
```

**Critical:** Listen on a port (e.g., `:12345`), not on `:80` or `:443` (those are used by the managed Caddy). Must be in range 1024-65535.

## Service

Create `~/.config/systemd/user/caddy.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/bin/caddy run --config /home/%u/Caddyfile
WorkingDirectory=/home/%u
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now caddy.service
```

## Web Backend

```bash
uberspace web backend add /myapp port 12345
```

## Notes

- TLS is handled by the U8 managed Caddy — don't configure TLS in your own Caddyfile
- Use case: you want Caddy-specific features (on-demand TLS, custom handlers) for a specific path
- For most apps, using `uberspace web backend add` directly to the app port is simpler
