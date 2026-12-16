---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Information about the maintenance and deployment of carltoncrafted.com
resource: agentmemory://observation/obs_mxkvjb2y_55bb2a4d3daf
tags: ["Apache vhost", "PHP development", "Samba mount", "docroot", "RapidWeaver", "discovery"]
timestamp: 2026-12-12T20:35:19.642526+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 7
confidence: 1
---
# Summary

The agent retrieved the specialized skill documentation for the carltoncrafted-website. This provides critical paths for the production docroot, SSH access, and the specific structure of the design gallery PHP file to avoid editing legacy files.

## Facts
- Production docroot is at pve.local `/alpha/sites/cc`
- Apache vhost config is `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- SSH access is via `ssh root@10.1.2.1`
- Design library is located at pve `/beta/design/Laser/Panels/Categories`
- The design gallery (`/designs/index.php`) is a single ~600 line PHP file with inline CSS/JS and is untracked in git
- Legacy RapidWeaver site resides in `/www/html/cc` and should NOT be edited

## Concepts
- Apache vhost
- PHP development
- Samba mount
- docroot
- RapidWeaver

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
