# Plausible on Uberspace 8

Privacy-first analytics. Elixir/OTP-based.

## Warning

Plausible requires Elixir, PostgreSQL, and significant RAM (~500MB+). The 1500M U8 limit makes this tight. Consider Umami as a lighter alternative.

## Database

```bash
psql -c "CREATE DATABASE ${USER}_plausible"
```

## Install

```bash
cd ~
git clone https://github.com/plausible/analytics.git
cd plausible
```

## Configuration

Create `~/plausible/.env` or configure via environment variables in the service file.

Key variables:
```
BASE_URL=https://stats.example.com
DATABASE_URL=postgresql://${USER}:PASSWORD@localhost:5432/${USER}_plausible
SECRET_KEY_BASE=generate-long-random-string
LISTEN_IP=0.0.0.0
PORT=8111
```

**Critical:** `LISTEN_IP=0.0.0.0`.

Build:
```bash
cd plausible
mix deps.get
mix ecto.migrate
mix phx.server
```

Or use the Docker release binary if available.

## Service

Create `~/.config/systemd/user/plausible.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/usr/bin/mix phx.server
WorkingDirectory=/home/%u/plausible
Environment=PORT=8111
Environment=LISTEN_IP=0.0.0.0
Environment=DATABASE_URL=postgresql://...
Environment=SECRET_KEY_BASE=...
Environment=BASE_URL=https://stats.example.com
Restart=on-failure
RestartSec=5s
```

## Web Backend

```bash
uberspace web domain add stats.example.com
uberspace web backend add stats.example.com port 8111 --force
```

## Notes

- RAM-heavy. Monitor with `journalctl --user`. Consider Umami instead.
- Requires PostgreSQL (not MariaDB)
