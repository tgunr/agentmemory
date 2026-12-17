---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Metadata and environment details for carltoncrafted.com
resource: agentmemory://observation/obs_mxqa2bis_57c6e78812cf
tags: ["Apache vhost", "Samba mount", "PHP development", "IntersectionObserver", "state synchronization", "discovery"]
timestamp: 2026-12-16T15:20:52.180286+00:00
source: agentmemory
session_id: local-f44acb5fcf9265897a7d9de79d5cdcec188d14becf7dc62363b709f981c41cc6
importance: 7
confidence: 1
---
# Summary

The agent retrieved technical documentation for the carltoncrafted-website skill. This provides critical paths for production deployment, server configuration, and specific implementation details for the design gallery's preview logic.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount path for Mac: `/Volumes/alpha/sites/cc`
- SSH access via `root@10.1.2.1` (davec has no home dir)
- Design library is located at pve `/beta/design/Laser/Panels/Categories`
- The Design Gallery (`/designs/index.php`) is a single 600-line file with inline CSS/JS and is untracked in git
- Preview mode state is synchronized across three locations: grid radio group, dialog radio group, and a hidden select element `#previewMode`

## Concepts
- Apache vhost
- Samba mount
- PHP development
- IntersectionObserver
- state synchronization

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
