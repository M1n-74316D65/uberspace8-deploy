# Nextcloud on Uberspace 8

Self-hosted file sync and collaboration platform. PHP-based.

## Prerequisites

```bash
# Switch to PHP 8.4 (default)
uberspace tool version set php 8.4

# Increase PHP limits
cat > ~/.config/php/nextcloud.ini << 'EOF'
memory_limit = 512M
upload_max_filesize = 16G
post_max_size = 16G
max_execution_time = 300
EOF

uberspace web php reload
```

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_nextcloud"
```

## Install

```bash
cd /var/www/virtual/$USER

# Download latest
wget https://download.nextcloud.com/server/releases/latest.tar.bz2
tar xjf latest.tar.bz2
rm latest.tar.bz2

# Replace default html with nextcloud
rm -f html/nocontent.html
rmdir html
ln -s nextcloud html
```

This makes `html` → `nextcloud`, so the source is not web-accessible (only `html`/public is served).

## Web Backend

Nextcloud runs through Apache + PHP, so the default backend works:

```bash
uberspace web backend add / apache
```

## Domain

```bash
uberspace web domain add cloud.example.com
```

## First-Run Setup

Visit `https://cloud.example.com`. In the installer:
- Database: MySQL/MariaDB
- Host: `localhost`
- Database: `${USER}_nextcloud`
- User: `${USER}`
- Password: from `my_print_defaults client`

## Cron for Background Jobs

```bash
crontab -e
```

Add:
```crontab
PATH=/home/$USER/bin:/usr/bin:/bin
*/5 * * * * r=$(($RANDOM % 121)); sleep ${r}s; php -f /var/www/virtual/$USER/nextcloud/cron.php >> /home/$USER/logs/nextcloud-cron.log 2>&1
```

Then in Nextcloud admin settings, set cron mode to "Cron".

## Notes

- Nextcloud is RAM-hungry. The 1500M limit may cause issues with many active users. Monitor with `journalctl --user`.
- For large file uploads, adjust `upload_max_filesize` and `post_max_size` in PHP config.
- Redis is available as a PHP extension for caching — add `Redis` config in `config.php`.
