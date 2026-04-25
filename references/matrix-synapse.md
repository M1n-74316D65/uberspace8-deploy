# Matrix Synapse on Uberspace 8

Decentralized chat server. Python-based.

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_synapse CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"
```

## Install

```bash
pip install --user matrix-synapse
```

## Configuration

```bash
# Generate config
python -m synapse.app.homeserver \
  --server-name matrix.example.com \
  --config-path ~/synapse/homeserver.yaml \
  --generate-config \
  --report-stats=no
```

Edit `~/synapse/homeserver.yaml`:
- Set `port` under listeners to `8008`
- Set `bind_addresses` to `['0.0.0.0']` — **not** `['127.0.0.1']`
- Configure database under `database`:
  ```yaml
  database:
    name: "ycopg2"
    args:
      database: "${USER}_synapse"
      user: "${USER}"
      password: "PASSWORD"
      host: "localhost"
      cp_min: 5
      cp_max: 10
  ```
- Or use MariaDB with `pymysql`:
  ```yaml
  database:
    name: "pymysql"
    args:
      database: "${USER}_synapse"
      user: "${USER}"
      password: "PASSWORD"
      host: "localhost"
  ```

Install the DB driver:
```bash
pip install --user pymysql
```

## Service

Create `~/.config/systemd/user/synapse.service`:

```ini
[Install]
WantedBy=default.target

[Service]
ExecStart=/home/%u/.local/bin/python -m synapse.app.homeserver --config-path /home/%u/synapse/homeserver.yaml
WorkingDirectory=/home/%u/synapse
Restart=on-failure
RestartSec=5s
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now synapse.service
```

## Web Backend

```bash
uberspace web domain add matrix.example.com
uberspace web backend add matrix.example.com port 8008 --force
```

## Federation

Matrix federation uses port 8448. Add a second backend:
```bash
uberspace web backend add matrix.example.com/_matrix port 8008
```

Or configure Caddy to handle `/_matrix/` and `/_synapse/` paths.

DNS SRV record for federation:
```
_matrix._tcp.matrix.example.com. SRV 10 5 443 matrix.example.com.
```

Or use `.well-known/matrix/server`:
```bash
mkdir -p /var/www/virtual/$USER/html/.well-known/matrix
echo '{"m.server": "matrix.example.com:443"}' > /var/www/virtual/$USER/html/.well-known/matrix/server
```

## Notes

- Synapse is Python and RAM-heavy. The 1500M limit may require careful tuning of worker processes
- Consider using PostgreSQL instead of MariaDB for better Synapse performance
- For small instances, SQLite works but isn't recommended for production
