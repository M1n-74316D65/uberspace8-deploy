# Miniflux on Uberspace 8

Minimalist RSS reader. Go binary.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_miniflux"
```

Or use PostgreSQL (recommended for Miniflux):
```bash
psql -c "CREATE DATABASE ${USER}_miniflux"
```

## Install

```bash
wget -O ~/bin/miniflux https://github.com/miniflux/v2/releases/latest/download/miniflux-linux-amd64
chmod +x ~/bin/miniflux
```

## Configuration

Set environment variables in the service file (see below), or create a config file.

## Service

Create `~/.config/systemd/user/miniflux.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/bin/miniflux
Environment=LISTEN_ADDR=0.0.0.0:8282
Environment=DATABASE_URL=user=%u password=PASSWORD host=localhost port=5432 dbname=%u_miniflux sslmode=disable
Environment=BASE_URL=https://rss.example.com
Environment=RUN_MIGRATIONS=1
Restart=on-failure
RestartSec=5s
```

**Critical:** `LISTEN_ADDR=0.0.0.0:8282` — not `127.0.0.1`.

```bash
systemctl --user daemon-reload
systemctl --user enable --now miniflux.service
```

## Web Backend

```bash
uberspace web domain add rss.example.com
uberspace web backend add rss.example.com port 8282 --force
```

## Notes

- Very lightweight — minimal RAM usage
- Creates admin user on first run: `miniflux -create-admin`
- PostgreSQL recommended over MariaDB for Miniflux
