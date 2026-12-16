---
type: CommandRun
title: Remote server reconnaissance via SSH
description: Exploring directory structures and Apache configuration on 10.1.2.1
resource: agentmemory://observation/obs_mxor30xl_0b0c86bc520b
tags: ["Apache VirtualHost", "PHP-FPM unix socket", "SSH remote command execution", "web server reconnaissance", "commandrun"]
timestamp: 2026-12-15T13:41:46.233430+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user executed remote commands via SSH to inspect the web application structure and Apache configuration. This revealed the document root, PHP handler configuration, and identified a missing auth directory.

## Facts
- Directory /alpha/sites/cc-admin exists and contains audit.log, config.php, login-attempts.json, and marks.json.
- The directory /alpha/sites/cc/auth does not exist.
- Apache DocumentRoot for carltoncrafted.com is /alpha/sites/cc.
- PHP 8.2-fpm is used via unix socket: /run/php/php8.2-fpm.sock.
- An alias exists: /panels maps to /beta/design/PanelWebcache.

## Concepts
- Apache VirtualHost
- PHP-FPM unix socket
- SSH remote command execution
- web server reconnaissance

## Files
- `/alpha/sites/cc-admin/config.php`
- `/alpha/sites/cc-admin/audit.log`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 5 · Confidence: 1_
