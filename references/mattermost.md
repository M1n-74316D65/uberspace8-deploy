# Mattermost on Uberspace 8

Self-hosted Slack alternative. Go binary.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_mattermost"
```

## Install

```bash
wget https://releases.mattermost.com/latest/mattermost-linux-amd64.tar.gz
tar -xzf mattermost-linux-amd64.tar.gz -C ~/
rm mattermost-linux-amd64.tar.gz
mkdir -p ~/mattermost/data
```

## Configuration

Edit `~/mattermost/config/config.json`:

- Set `ServiceSettings.ListenAddress` to `:8065` (defaults to `:8065` which is `0.0.0.0:8065` — correct)
- Set `SqlSettings.DriverName` to `mysql`
- Set `SqlSettings.DataSource` to `${USER}:PASSWORD@tcp(localhost:3306)/${USER}_mattermost?charset=utf8mb4`
- Set `ServiceSettings.SiteURL` to `https://chat.example.com`

## Service

Create `~/.config/systemd/user/mattermost.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/mattermost/bin/mattermost
WorkingDirectory=/home/%u/mattermost
Environment=MM_SQLSETTINGS_DRIVERNAME=mysql
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now mattermost.service
```

## Web Backend

```bash
uberspace web domain add chat.example.com
uberspace web backend add chat.example.com port 8065 --force
```

## Notes

- Mattermost uses WebSocket for real-time — works through Caddy
- RAM-hungry app. Consider the 1500M limit. Monitor via `journalctl --user`
- For team use, configure email invitations via SMTP (see mail setup in main skill)
