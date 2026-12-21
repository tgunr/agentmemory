---
type: CommandRun
title: Inspect Apache vhost configs and public IP on remote server
description: SSH to davec@10.1.2.1; cat three apache2 site configs and compare public IPs
resource: agentmemory://observation/obs_mvdszrs2_8bcde03ef625
tags: ["Apache virtual host", "VirtualHost", "Let's Encrypt SSL", "php-fpm socket proxy", "HTTPS redirect RewriteRule", "公開IP確認", "NAT public IP", "commandrun"]
timestamp: 2026-10-18T12:30:21.022894+00:00
source: agentmemory
session_id: 20261018_072104_8693cd
importance: 6
confidence: 1
---
# Summary

Read the Apache site configurations on the remote host davec@10.1.2.1 to compare the carltoncreation and carltoncrafted vhosts. Both domains serve the same DocumentRoot, but only the crafted SSL vhost routes PHP through php8.2-fpm. The public IP check confirmed both the local machine and the remote server egress via 98.96.55.218.

## Facts
- carltoncreation.conf: port 80 vhost, ServerName carltoncreation.com, DocumentRoot /alpha/sites/cc, Redirects to HTTPS via RewriteRule (appears duplicated)
- carltoncrafted.com-le-ssl.conf: port 443 vhost, ServerName carltoncrafted.com, DocumentRoot /alpha/sites/cc, PHP via proxy:unix:/run/php/php8.2-fpm.sock|fcgi://localhost/, Let's Encrypt certs for carltoncrafted.com
- carltoncreation-le-ssl.conf: port 443 vhost, ServerName carltoncreation.com, DocumentRoot /alpha/sites/cc, Let's Encrypt certs for carltoncreation.com, no PHP-FPM handler (differs from crafted config)
- Both vhosts share the same DocumentRoot /alpha/sites/cc
- Local public IP (curl api.ipify.org) = 98.96.55.218
- Remote server public IP (curled from davec@10.1.2.1) = 98.96.55.218 (same external IP/NAT)

## Concepts
- Apache virtual host
- VirtualHost
- Let's Encrypt SSL
- php-fpm socket proxy
- HTTPS redirect RewriteRule
- 公開IP確認
- NAT public IP

## Files
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation-le-ssl.conf`
- `/alpha/sites/cc`

_Importance: 6 · Confidence: 1_
