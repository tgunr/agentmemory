---
type: CommandRun
title: SSH reconnaissance of remote web server at 10.1.2.1
description: Listed /www/html/ and /www/, checked for web server binaries
resource: agentmemory://observation/obs_mtr4t5d8_5bc5b7ec276c
tags: ["SSH remote reconnaissance", "Apache web server", "Linux document root", "file permissions", "commandrun"]
timestamp: 2026-09-07T11:02:43.044924+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Ran an SSH reconnaissance command on 10.1.2.1 to inventory the web server environment. Found Apache2 as the installed web server with document roots under /www/html/ and /www/, identified symlinks to admin tools (froxlor, phpmyadmin, phppgadmin), and confirmed no caddy or nginx presence. This establishes the hosting stack for further debugging or deployment work.

## Facts
- Connected via SSH as davec@10.1.2.1
- /www/html/ is owned by www-data and contains HTML files, symlinks (froxlor, phpmyadmin, phppgadmin, RouterOS, etc.), and project directories
- apache2 binary found at /usr/sbin/apache2; caddy and nginx not installed
- /etc/nginx/ exists but listed no config files; /etc/caddy/ is absent
- /www/ contains html, build, error, IPN, manual, nextcloud backup, and other directories with mixed www-data/davec/root ownership

## Concepts
- SSH remote reconnaissance
- Apache web server
- Linux document root
- file permissions

## Files
- `/www/html/`
- `/www/`
- `/usr/sbin/apache2`

_Importance: 5 · Confidence: 1_
