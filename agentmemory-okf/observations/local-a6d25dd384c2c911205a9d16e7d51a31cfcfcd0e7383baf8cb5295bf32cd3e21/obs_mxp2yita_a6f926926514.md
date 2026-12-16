---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Overview of carltoncrafted.com maintenance and architecture
resource: agentmemory://observation/obs_mxp2yita_a6f926926514
tags: ["PHP development", "Apache vhost", "Samba mount", "state synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T19:14:11.518074+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 7
confidence: 1
---
# Summary

The agent discovered the `carltoncrafted-website` skill, which provides critical operational details for maintaining carltoncrafted.com. It identifies the correct production paths, warns against legacy RapidWeaver directories, and specifies how to manage the complex preview-mode state in the design gallery.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount for Mac access: `/Volumes/alpha/sites/cc`
- SSH access for pve: `ssh root@10.1.2.1` (root only)
- The design gallery is a single PHP file `/designs/index.php` containing ~600 lines of inline CSS/JS
- The design gallery files are untracked in git; must be copied to `/tmp` before editing
- Preview-mode state must be synchronized across three locations: grid radio group, dialog radio group, and a hidden select element

## Concepts
- PHP development
- Apache vhost
- Samba mount
- state synchronization
- IntersectionObserver

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
