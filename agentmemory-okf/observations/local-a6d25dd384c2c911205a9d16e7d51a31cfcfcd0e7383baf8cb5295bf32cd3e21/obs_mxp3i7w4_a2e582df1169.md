---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Internal documentation for carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxp3i7w4_a2e582df1169
tags: ["Apache vhost configuration", "Samba mount", "PHP site maintenance", "State synchronization", "discovery"]
timestamp: 2026-12-15T19:29:30.484015+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 7
confidence: 1
---
# Summary

Retrieved detailed operational documentation for the carltoncrafted.com website. This includes critical path information for production vs. legacy sites, SSH access constraints, and specific implementation details for the design gallery's preview state management.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac Samba path: `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only, no davec home dir)
- Design library: pve `/beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- Legacy site location: `/www/html/cc` (RapidWeaver, do not edit)
- Design Gallery (`/designs/index.php`) is a single 600-line PHP file with inline CSS/JS
- Design Gallery files are untracked in git; copy to `/tmp` before editing

## Concepts
- Apache vhost configuration
- Samba mount
- PHP site maintenance
- State synchronization

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
