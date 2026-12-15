---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Context for maintaining carltoncrafted.com
resource: agentmemory://observation/obs_mxomqfp0_33f2d66c1ba5
tags: ["PHP website maintenance", "Apache vhost configuration", "Samba mount", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T11:40:00.372299+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 7
confidence: 1
---
# Summary

The agent retrieved the documentation for the carltoncrafted-website skill. This provides critical mapping of production docroots, SSH access details, and technical implementation details for the design gallery to avoid editing the wrong legacy files.

## Facts
- Production docroot is pve.local `/alpha/sites/cc`
- Apache vhost config is at `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac Samba mount path is `/Volumes/alpha/sites/cc`
- SSH access via `ssh root@10.1.2.1` (root only)
- The design gallery (`/designs/index.php`) is a single 600-line PHP file with inline CSS/JS and is untracked in git
- Preview-mode state is managed via three locations: grid radio group, dialog radio group, and a hidden select element `#previewMode`

## Concepts
- PHP website maintenance
- Apache vhost configuration
- Samba mount
- State synchronization
- IntersectionObserver

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
