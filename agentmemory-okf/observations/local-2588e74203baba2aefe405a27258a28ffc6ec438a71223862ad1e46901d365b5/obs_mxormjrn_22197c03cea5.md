---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Metadata and operational guidelines for carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxormjrn_22197c03cea5
tags: ["PHP development", "Apache vhost configuration", "Samba mount access", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T13:56:57.107310+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 7
confidence: 1
---
# Summary

Retrieved the operational manual for the carltoncrafted website. The skill provides critical information about document roots, deployment paths, and specific technical quirks regarding the design gallery's state management and git status.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost config: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- SSH access: `ssh root@10.1.2.1` (pve)
- Design library location: pve `/beta/design/Laser/Panels/Categories`, mounted at `/Volumes/design`
- Design gallery (`/designs/index.php`) is a ~600 line self-contained PHP file with inline CSS/JS
- Design gallery files are untracked in git; must backup to `/tmp` before editing
- Preview mode state is synchronized across three elements: a grid radio group, a dialog radio group, and a hidden select element (`#previewMode`)

## Concepts
- PHP development
- Apache vhost configuration
- Samba mount access
- State synchronization
- IntersectionObserver

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
