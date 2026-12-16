---
type: discovery
title: Skill discovery: carltoncrafted-website
description: Contextual information for managing carltoncrafted.com
resource: agentmemory://observation/obs_mxonn4rq_6d5ab4a157bd
tags: ["PHP website maintenance", "Apache vhost configuration", "Samba mount", "Design gallery implementation", "RapidWeaver legacy site", "discovery"]
timestamp: 2026-12-15T12:05:25.862081+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 7
confidence: 1
---
# Summary

The agent retrieved the specific skill definition for managing the carltoncrafted website. This provides critical paths for production, configuration, and the design gallery, while warning against using the legacy RapidWeaver directory.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount path: `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only)
- The design gallery at `/designs/index.php` is a ~600 line self-contained PHP file (markup, CSS, JS) and is not tracked in git.
- Design library location: pve `/beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- Legacy RapidWeaver site at `/www/html/cc` is NOT the live docroot and should be avoided.

## Concepts
- PHP website maintenance
- Apache vhost configuration
- Samba mount
- Design gallery implementation
- RapidWeaver legacy site

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
