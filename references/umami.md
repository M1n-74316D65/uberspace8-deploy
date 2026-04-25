# Umami on Uberspace 8

Privacy-first web analytics. Node.js-based.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_umami"
```

Or PostgreSQL (recommended):
```bash
psql -c "CREATE DATABASE ${USER}_umami"
```

## Install

```bash
cd ~
git clone https://github.com/umami-software/umami.git
cd umami
npm install
```

## Configuration

Create `~/umami/.env`:

```
DATABASE_URL=mysql://${USER}:PASSWORD@localhost:3306/${USER}_umami
# Or for PostgreSQL:
# DATABASE_URL=postgresql://${USER}:PASSWORD@localhost:5432/${USER}_umami
PORT=3100
HOSTNAME=0.0.0.0
```

**Critical:** `HOSTNAME=0.0.0.0` — not `localhost`.

Run migrations:
```bash
cd ~/umami
npm run build
npx prisma migrate deploy
```

## Service

Create `~/.config/systemd/user/umami.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/usr/bin/npm start
WorkingDirectory=/home/%u/umami
Environment=NODE_ENV=production
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now umami.service
```

## Web Backend

```bash
uberspace web domain add stats.example.com
uberspace web backend add stats.example.com port 3100 --force
```

## Notes

- Default login: admin/umami — change immediately
- Very lightweight — ~50MB RAM typical
- PostgreSQL recommended over MariaDB for Umami
