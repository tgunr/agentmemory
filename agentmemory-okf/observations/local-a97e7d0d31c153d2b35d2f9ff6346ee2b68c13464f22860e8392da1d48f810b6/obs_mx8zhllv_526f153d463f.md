---
type: CommandRun
title: Inspected PHP-FPM pool configs on 10.1.2.1
description: SSH grep of PHP 8.2 FPM www.conf pool settings
resource: agentmemory://observation/obs_mx8zhllv_526f153d463f
tags: ["PHP-FPM", "pool configuration", "Unix domain socket", "open_basedir", "PHP 8.2", "commandrun"]
timestamp: 2026-12-04T12:52:44.323833+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 2
confidence: 1
---
# Summary

A remote SSH inspection found two PHP 8.2 FPM pools on 10.1.2.1, each using a distinct Unix socket and the same open_basedir path. This confirms the available FPM socket and filesystem restriction layout for deployment or debugging.

## Facts
- Ran a remote SSH command as root@10.1.2.1 to grep /etc/php/8.2/fpm/pool.d/www.conf for section headers, listen directives, and open_basedir settings.
- Pool [www] is at line 1, listens on Unix socket /run/php/php8.2-fpm.sock at line 4, and sets php_admin_value[open_basedir] = /var/www/html:/www:/alpha/sites:/tmp at line 15.
- Pool [sites] is at line 57, listens on Unix socket /run/php/php8.2-fpm-sites.sock at line 60, and sets the same open_basedir path at line 71.
- Command exit code was 0, status was ok, and duration was 1700 ms with no error.

## Concepts
- PHP-FPM
- pool configuration
- Unix domain socket
- open_basedir
- PHP 8.2

## Files
- `/etc/php/8.2/fpm/pool.d/www.conf`

_Importance: 2 · Confidence: 1_
