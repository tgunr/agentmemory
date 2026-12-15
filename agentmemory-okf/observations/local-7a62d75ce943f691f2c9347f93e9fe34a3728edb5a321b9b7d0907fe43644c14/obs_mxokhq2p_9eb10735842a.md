---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Metadata and technical architecture for carltoncrafted.com maintenance
resource: agentmemory://observation/obs_mxokhq2p_9eb10735842a
tags: ["PHP web development", "Apache vhost configuration", "Samba mount", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T10:37:14.689274+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 7
confidence: 1
---
# Summary

Discovered the technical specifications and operational constraints for the carltoncrafted.com website. Key information includes the correct production docroot, SSH access details, and specific synchronization requirements for the design gallery's preview mode logic.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost config: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount (Mac): `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only access on pve)
- Design library: `pve /beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- Legacy site warning: `/www/html/cc` is an old RapidWeaver site and is NOT the live docroot
- Design Gallery (`/designs/index.php`) is a ~600 line self-contained file and is not tracked in git
- Preview mode state must be synchronized across: grid radio group, dialog radio group, and hidden select `#previewMode`

## Concepts
- PHP web development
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
