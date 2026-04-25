# HedgeDoc on Uberspace 8

Collaborative markdown notes (formerly CodiMD). Node.js-based.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_hedgedoc"
```

## Install

```bash
cd ~
git clone https://github.com/hedgedoc/hedgedoc.git
cd hedgedoc
npm install
npm run build
```

## Configuration

Create `config.json` in the hedgedoc directory:

```json
{
  "domain": "pad.example.com",
  "port": 3000,
  "host": "0.0.0.0",
  "db": {
    "dialect": "mysql",
    "host": "localhost",
    "database": "${USER}_hedgedoc",
    "username": "${USER}",
    "password": "PASSWORD_FROM_MY_CNF"
  },
  "sessionSecret": "generate-a-random-string-here"
}
```

**Critical:** `host` must be `"0.0.0.0"`, not `"localhost"`.

## Service

Create `~/.config/systemd/user/hedgedoc.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/usr/bin/node ~/hedgedoc/app.js
WorkingDirectory=/home/%u/hedgedoc
Environment=NODE_ENV=production
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now hedgedoc.service
```

## Web Backend

```bash
uberspace web domain add pad.example.com
uberspace web backend add pad.example.com port 3000 --force
```

## Notes

- HedgeDoc uses WebSockets for real-time editing — U8's Caddy passes them automatically
- Default port 3000; change in both `config.json` and the service file if needed
