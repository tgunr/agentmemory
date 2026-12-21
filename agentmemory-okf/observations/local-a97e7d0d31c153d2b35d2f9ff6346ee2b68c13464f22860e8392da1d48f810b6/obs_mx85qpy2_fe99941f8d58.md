---
type: CommandRun
title: Read remote Apache SSL vhost config via SSH
description: SSH to root@10.1.2.1, catted carltoncrafted.com-le-ssl.conf
resource: agentmemory://observation/obs_mx85qpy2_fe99941f8d58
tags: ["Apache virtual host", "SSL/TLS configuration", "Let's Encrypt", "Apache設定", "commandrun"]
timestamp: 2026-12-03T23:00:01.370582+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 3
confidence: 1
---
# Summary

Retrieved the Apache SSL virtual host configuration for carltoncrafted.com from a remote server at 10.1.2.1 via SSH. The config serves content from /var/www/html/cc over HTTPS with Let's Encrypt certificates, but PHP-FPM handling is currently disabled via commented-out FilesMatch directives.

## Facts
- Executed: ssh root@10.1.2.1 'cat /etc/apache2/sites-available/carltoncrafted.com-le-ssl.conf'
- Exit code 0, no error; command succeeded
- VirtualHost *:443 for ServerName carltoncrafted.com
- DocumentRoot /var/www/html/cc; AllowOverride All; Require all granted
- DirectoryIndex: index.html index.php welcome.php
- SSL certificates from Let's Encrypt: fullchain.pem and privkey.pem under /etc/letsencrypt/live/carltoncrafted.com/
- PHP-FPM proxy handler lines (proxy:fcgi://127.0.0.1:9000 and proxy:unix:/run/php/php8.2-fpm.sock) are commented out
- ErrorLog /carltoncrafted-error.log; CustomLog /carltoncrafted-access.log combined

## Concepts
- Apache virtual host
- SSL/TLS configuration
- Let's Encrypt
- Apache設定

## Files
- `/etc/apache2/sites-available/carltoncrafted.com-le-ssl.conf`

_Importance: 3 · Confidence: 1_
