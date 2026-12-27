---
type: CommandRun
title: Inspected Apache SSL vhost config on remote server
description: SSH to root@10.1.2.1; read carltoncrafted.com-le-ssl.conf and checked symlink status
resource: agentmemory://observation/obs_mx8yunt2_cd7ebccb7867
tags: ["Apache virtual host", "SSL/TLS", "Let's Encrypt", "PHP-FPM", "Apache mod_ssl", "commandrun"]
timestamp: 2026-12-04T12:34:54.086006+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

An SSH command inspected the live Apache SSL virtual host configuration for carltoncrafted.com on a remote server. The config serves PHP through PHP 8.2-FPM over a Unix socket, uses Let's Encrypt TLS certificates, and the config file is a regular file rather than a symlink. This documents the current production web server setup for the domain.

## Facts
- Command ran via SSH to root@10.1.2.1, exit code 0, duration 460ms
- File /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf is a regular file (not a symlink), 947 bytes, owned by root
- Apache SSL VirtualHost listens on *:443 for ServerName carltoncrafted.com
- DocumentRoot is /alpha/sites/cc with DirectoryIndex index.html index.php welcome.php
- PHP files handled via proxy to unix:/run/php/php8.2-fpm.sock|fcgi://localhost/
- SSL uses Let's Encrypt certificates: fullchain.pem and privkey.pem under /etc/letsencrypt/live/carltoncrafted.com/
- Options Indexes FollowSymLinks Includes ExecCGI enabled; AllowOverride All; Require all granted

## Concepts
- Apache virtual host
- SSL/TLS
- Let's Encrypt
- PHP-FPM
- Apache mod_ssl

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 5 · Confidence: 1_
