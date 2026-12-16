---
type: discovery
title: Discovery of carltoncrafted-website skill documentation
description: Technical specifications for maintaining carltoncrafted.com
resource: agentmemory://observation/obs_mxon15gj_08d71a90cc1a
tags: ["PHP maintenance", "Apache vhost", "Samba mount", "web deployment", "state synchronization", "discovery"]
timestamp: 2026-12-15T11:48:20.323616+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 7
confidence: 1
---
# Summary

The agent retrieved the skill definition for 'carltoncrafted-website', which provides critical environment details, paths, and maintenance warnings. This includes specific instructions on identifying the correct production docroot to avoid editing legacy RapidWeaver files and how to manage the untracked design gallery file.

## Facts
- Production docroot is located at pve.local `/alpha/sites/cc`
- Apache vhost configuration: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac access via Samba mount at `/Volumes/alpha/sites/cc`
- SSH access is restricted to `root@10.1.2.1`
- Design library is at pve `/beta/design/Laser/Panels/Categories`, mounted at `/Volumes/design`
- The Design Gallery (`/designs/index.php`) is a large, self-contained file with inline CSS/JS and is not tracked in git
- Preview mode state must be synchronized across a grid radio group, a dialog radio group, and a hidden select element

## Concepts
- PHP maintenance
- Apache vhost
- Samba mount
- web deployment
- state synchronization

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/beta/design/Laser/Panels/Categories`
- `/Volumes/design`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
