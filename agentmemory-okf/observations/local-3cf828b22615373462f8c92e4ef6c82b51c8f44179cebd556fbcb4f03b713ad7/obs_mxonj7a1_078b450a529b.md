---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Identification of website maintenance parameters and docroot locations
resource: agentmemory://observation/obs_mxonj7a1_078b450a529b
tags: ["Apache vhost", "Samba mount", "PHP maintenance", "DocumentRoot", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T12:02:22.489306+00:00
source: agentmemory
session_id: local-3cf828b22615373462f8c92e4ef6c82b51c8f44179cebd556fbcb4f03b713ad7
importance: 7
confidence: 1
---
# Summary

The agent discovered the specific maintenance skill for the carltoncrafted.com website. This provides critical information regarding the production docroot, server configuration, and specific technical pitfalls like the untracked gallery file and the multi-state preview mode logic.

## Facts
- Production docroot is pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac Samba mount path: `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only access on pve)
- Design gallery is located at `/designs/index.php` and uses files from `/beta/design/Laser/Panels/Categories`
- The gallery `index.php` is untracked in git and requires copying to `/tmp` before editing
- The design gallery preview mode state is controlled by three elements: a grid radio group, a dialog radio group, and a hidden select element `#previewMode`

## Concepts
- Apache vhost
- Samba mount
- PHP maintenance
- DocumentRoot
- IntersectionObserver

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
