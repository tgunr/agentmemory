---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Metadata for maintaining carltoncrafted.com
resource: agentmemory://observation/obs_mxoo1nxc_51ba900c251d
tags: ["PHP web maintenance", "Apache vhost configuration", "Samba mount", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T12:16:43.872093+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 7
confidence: 1
---
# Summary

The agent discovered the specific environment and technical constraints for the carltoncrafted.com website. Key findings include the true production docroot (to avoid legacy RapidWeaver files) and the complex state management required for the design gallery preview modes.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost config: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac access via Samba mount: `/Volumes/alpha/sites/cc`
- SSH access requires root on `10.1.2.1` (davec has no home dir)
- The Design Gallery (`/designs/index.php`) is a large, self-contained PHP file (~600 lines) and is untracked in git
- Preview-mode state is synchronized across three elements: grid radio group, dialog radio group, and a hidden `#previewMode` select

## Concepts
- PHP web maintenance
- Apache vhost configuration
- Samba mount
- State synchronization
- IntersectionObserver

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
