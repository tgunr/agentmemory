---
type: CommandRun
title: Remote PHP-FPM pool configuration inspection via SSH
description: SSH to root@10.1.2.1 listing /etc/php/8.2/fpm/pool.d/ and grepping pool settings
resource: agentmemory://observation/obs_mx8zgvef_c4594f5361a1
tags: ["PHP-FPM pool configuration", "open_basedir restriction", "SSH remote system inspection", "commandrun"]
timestamp: 2026-12-04T12:52:10.359054+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on 10.1.2.1 to inspect PHP-FPM pool configurations for PHP 8.2. The output shows two active pools (nextcloud and www) both running as www-data with distinct sockets and open_basedir restrictions. A process listing attempt failed because no php-fpm process matched the glob pattern, suggesting the service may not be running under that name or the shell glob expanded incorrectly.

## Facts
- SSH target: root@10.1.2.1, PHP version 8.2
- Pool directory /etc/php/8.2/fpm/pool.d/ contains: nextcloud.conf, www.conf, www.conf.backup
- nextcloud.conf: user=www-data, group=www-data, listen=/run/php/php8.2-fpm-nextcloud.sock, open_basedir=/var/www/nextcloud:/home/nextcloud:/var/log/nextcloud:/tmp:/var/lib/php/sessions:/usr/bin
- www.conf: user=www-data, group=www-data, listen=/run/php/php8.2-fpm.sock and /run/php/php8.2-fpm-sites.sock, open_basedir=/var/www/html:/www:/alpha/sites:/tmp
- php-fpm process listing failed (zsh: no matches found: php-fpm*)
- Command exit code 0, no error

## Concepts
- PHP-FPM pool configuration
- open_basedir restriction
- SSH remote system inspection

## Files
- `/etc/php/8.2/fpm/pool.d/nextcloud.conf`
- `/etc/php/8.2/fpm/pool.d/www.conf`
- `/etc/php/8.2/fpm/pool.d/www.conf.backup`

_Importance: 5 · Confidence: 1_
