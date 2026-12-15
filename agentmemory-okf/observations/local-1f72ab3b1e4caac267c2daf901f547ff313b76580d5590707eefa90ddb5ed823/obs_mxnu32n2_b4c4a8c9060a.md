---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Technical overview of carltoncrafted.com maintenance and deployment
resource: agentmemory://observation/obs_mxnu32n2_b4c4a8c9060a
tags: ["Apache vhost configuration", "Samba mount", "PHP single-file architecture", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-14T22:18:01.118258+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 7
confidence: 1
---
# Summary

The agent identified the specific skill and technical documentation for managing carltoncrafted.com. It provides critical paths for production files, warns against using legacy RapidWeaver directories, and outlines the complex state management required for the design gallery's preview modes.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount path: `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only)
- Design library: `pve /beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- The design gallery (`/designs/index.php`) is a single ~600 line PHP file with inline CSS/JS and is untracked in git.
- Preview mode state must be synchronized across three locations: grid radio group, dialog radio group, and a hidden select element (`#previewMode`).

## Concepts
- Apache vhost configuration
- Samba mount
- PHP single-file architecture
- State synchronization
- IntersectionObserver

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
