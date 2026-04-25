# Grafana on Uberspace 8

Dashboard and monitoring. Go binary.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_grafana"
```

Or use SQLite (default, sufficient for small instances).

## Install

```bash
wget -O /tmp/grafana.tar.gz https://dl.grafana.com/oss/release/grafana-latest.linux-amd64.tar.gz
tar -xzf /tmp/grafana.tar.gz -C ~/
rm /tmp/grafana.tar.gz
mv ~/grafana-* ~/grafana  # rename versioned directory
```

## Configuration

Edit `~/grafana/conf/custom.ini`:

```ini
[server]
http_addr = 0.0.0.0
http_port = 3456
domain = dashboard.example.com
root_url = https://dashboard.example.com

[database]
type = mysql
host = localhost:3306
name = ${USER}_grafana
user = ${USER}
password = PASSWORD_FROM_MY_CNF
```

**Critical:** `http_addr = 0.0.0.0`.

## Service

Create `~/.config/systemd/user/grafana.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/grafana/bin/grafana-server --config=/home/%u/grafana/conf/custom.ini --homepath=/home/%u/grafana
WorkingDirectory=/home/%u/grafana
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now grafana.service
```

## Web Backend

```bash
uberspace web domain add dashboard.example.com
uberspace web backend add dashboard.example.com port 3456 --force
```

## Notes

- Default login: admin/admin — change immediately
- WebSocket support for live dashboards works through Caddy
- Can connect to external data sources via HTTP
