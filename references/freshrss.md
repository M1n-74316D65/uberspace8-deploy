# FreshRSS on Uberspace 8

Self-hosted RSS reader. PHP-based.

## Prerequisites

```bash
# Ensure PHP 8.4
uberspace tool version set php 8.4

# Increase PHP limits
cat > ~/.config/php/freshrss.ini << 'EOF'
memory_limit = 256M
max_execution_time = 120
EOF

uberspace web php reload
```

## Database

```bash
mariadb -e "CREATE DATABASE ${USER}_freshrss"
```

## Install

```bash
cd /var/www/virtual/$USER
git clone https://github.com/FreshRSS/FreshRSS.git
rm -f html/nocontent.html
rmdir html
ln -s FreshRSS/p html
```

This makes `html` → `FreshRSS/p` (the public directory), keeping source code out of DocumentRoot.

## Web Backend

Uses Apache + PHP, so default works:
```bash
uberspace web backend add / apache
```

## Domain

```bash
uberspace web domain add rss.example.com
```

## First-Run Setup

Visit `https://rss.example.com`. Installer will ask for database credentials:
- Host: `localhost`
- Database: `${USER}_freshrss`
- User: `${USER}`
- Password: from `my_print_defaults client`

## Cron for Feed Updates

```bash
crontab -e
```

Add:
```crontab
PATH=/home/$USER/bin:/usr/bin:/bin
*/10 * * * * r=$(($RANDOM % 121)); sleep ${r}s; php /var/www/virtual/$USER/FreshRSS/app/actualize_script.php >> /home/$USER/logs/freshrss-cron.log 2>&1
```

## Notes

- Lightweight — well within RAM limits
- Supports multiple users and extensions
