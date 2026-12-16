---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Identification of website maintenance protocols and environment details
resource: agentmemory://observation/obs_mxormgrl_1f2b0814509d
tags: ["PHP maintenance", "Apache vhost", "Samba mount", "Production deployment", "Design gallery architecture", "discovery"]
timestamp: 2026-12-15T13:56:53.217120+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 7
confidence: 1
---
# Summary

Discovered the technical profile for the carltoncrafted.com website. This includes critical environment paths, deployment verification steps, and warnings about legacy directories and git-untracked files in the design gallery.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount path for Mac: `/Volumes/alpha/sites/cc`
- SSH access to production: `ssh root@10.1.2.1` (root only)
- The design gallery is at `/designs/index.php` and is untracked by git; must be backed up to `/tmp` before editing
- Design library location: pve `/beta/design/Laser/Panels/Categories`, mounted at `/Volumes/design`
- The `/www/html/cc` directory is legacy RapidWeaver content and is NOT the live docroot

## Concepts
- PHP maintenance
- Apache vhost
- Samba mount
- Production deployment
- Design gallery architecture

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
