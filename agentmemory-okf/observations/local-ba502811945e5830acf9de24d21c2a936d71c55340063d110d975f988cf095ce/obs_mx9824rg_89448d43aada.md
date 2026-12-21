---
type: CommandRun
title: SSH inspection of /alpha/sites/cc/designs, PHP version, apache status, thumbnails
description: Verified remote server state for gallery/designs deployment
resource: agentmemory://observation/obs_mx9824rg_89448d43aada
tags: ["SSH remote inspection", "PHP 8.4", "Apache systemd service", "file permissions/ownership", "DXF thumbnail cache", "gallery backups", "commandrun"]
timestamp: 2026-12-04T16:52:39.196298+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

A remote SSH check confirmed the deployment targets exist: a small index.php lives in /alpha/sites/cc/designs, a root-owned /root/gallery-backups directory is present, Apache is running on PHP 8.4.27, and DXF thumbnail PNGs exist under /beta/design/PanelWebcache/thumbs/Floral/Part1/Dxf. This establishes the baseline environment state before any code change or migration.

## Facts
- SSH to root@10.1.2.1 succeeded (exit_code 0)
- /alpha/sites/cc/designs exists, owned by davec:davec, perms drwxrwxr-x, created Dec 4 10:45
- /root/gallery-backups exists, owned root:root, perms drwxr-xr-x, created Dec 4 10:42
- /alpha/sites/cc/designs/index.php is 19114 bytes, owned root:root, perms -rw-r--r--
- PHP CLI is 8.4.27 (built Oct 21 2026)
- apache2 systemd service is active
- /beta/design/PanelWebcache/thumbs/Floral/Part1/Dxf contains PNG thumbs: 10.dxf.png, 11.dxf.png, 12.dxf.png, 13.dxf.png, 1.dxf.png (total 892, dates Dec 4 06:11)

## Concepts
- SSH remote inspection
- PHP 8.4
- Apache systemd service
- file permissions/ownership
- DXF thumbnail cache
- gallery backups

## Files
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/designs`
- `/root/gallery-backups`
- `/beta/design/PanelWebcache/thumbs/Floral/Part1/Dxf`

_Importance: 3 · Confidence: 1_
