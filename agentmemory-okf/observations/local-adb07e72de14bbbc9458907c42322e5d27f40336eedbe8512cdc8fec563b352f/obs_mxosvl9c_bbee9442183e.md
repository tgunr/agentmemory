---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Metadata and environment details for carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxosvl9c_bbee9442183e
tags: ["Apache vhost configuration", "Samba mount", "PHP web development", "docroot identification", "design gallery rendering", "discovery"]
timestamp: 2026-12-15T14:31:58.560904+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 7
confidence: 1
---
# Summary

Discovered the operational context for the carltoncrafted.com website. Identified the correct production docroot to avoid editing legacy RapidWeaver files and noted specific technical requirements for updating the design gallery's preview modes.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac Samba path: `/Volumes/alpha/sites/cc`
- SSH Access: `ssh root@10.1.2.1` (root only)
- Design library: `/beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- The `/www/html/cc` directory is legacy RapidWeaver content and is NOT the live docroot
- The design gallery (`/designs/index.php`) is a single 600-line PHP file with inline CSS/JS and is untracked in git

## Concepts
- Apache vhost configuration
- Samba mount
- PHP web development
- docroot identification
- design gallery rendering

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
