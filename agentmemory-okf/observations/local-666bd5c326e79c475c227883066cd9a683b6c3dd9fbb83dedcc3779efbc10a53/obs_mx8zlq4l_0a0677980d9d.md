---
type: CommandRun
title: SSH probe of 10.1.2.1 web directories
description: terminal command checked remote hostname, /var/www contents, and apple-all directories
resource: agentmemory://observation/obs_mx8zlq4l_0a0677980d9d
tags: ["SSH", "remote host discovery", "web server directory enumeration", "Linux filesystem search", "commandrun"]
timestamp: 2026-12-04T12:55:56.805260+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 1
---
# Summary

An SSH command was run against 10.1.2.1 to inspect its web root directories and search for an apple-all directory. The remote host is named pve and has several /var/www sites, but no apple-all directory was found within maxdepth 5. This establishes the remote server layout for subsequent deployment or maintenance work.

## Facts
- Command run: ssh -o ConnectTimeout=10 root@10.1.2.1 'hostname; ls -d /var/www/*/ 2>/dev/null | head -40; find / -maxdepth 5 -name "apple-all" -type d 2>/dev/null | head'
- SSH to root@10.1.2.1 succeeded; remote hostname returned pve.
- /var/www contains archive, backups, html, nextcloud, nextcloud-old-33.0.10, and projects directories.
- The apple-all directory search returned no matches within maxdepth 5.
- Command exited with code 0; tool duration was 79331 ms and timeout was 120 seconds.

## Concepts
- SSH
- remote host discovery
- web server directory enumeration
- Linux filesystem search

## Files
- `/var/www/archive/`
- `/var/www/backups/`
- `/var/www/html/`
- `/var/www/nextcloud/`
- `/var/www/nextcloud-old-33.0.10/`
- `/var/www/projects/`

_Importance: 3 · Confidence: 1_
