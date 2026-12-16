---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Detailed documentation for managing carltoncrafted.com
resource: agentmemory://observation/obs_mxosvov7_f128404137b0
tags: ["PHP development", "Apache vhost configuration", "Samba mount", "State synchronization", "Design gallery", "discovery"]
timestamp: 2026-12-15T14:32:03.235696+00:00
source: agentmemory
session_id: local-7350fd1bc93ff9856d8553a6c895bcf6b4015adaa64d734c627bccf96965f47d
importance: 7
confidence: 1
---
# Summary

The agent retrieved technical documentation for the carltoncrafted website skill. This includes critical path information, deployment details, and specific warnings about legacy directories and state synchronization in the design gallery.

## Facts
- Production docroot: pve.local `/alpha/sites/cc`
- Apache vhost: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Samba mount path: `/Volumes/alpha/sites/cc`
- SSH access: `ssh root@10.1.2.1` (root only)
- Design library: pve `/beta/design/Laser/Panels/Categories`, mounted `/Volumes/design`
- The design gallery (`/designs/index.php`) is a single large PHP file with inline CSS/JS and is not tracked by git.
- Preview-mode state is synchronized across a grid radio group, a dialog radio group, and a hidden HTML select element.

## Concepts
- PHP development
- Apache vhost configuration
- Samba mount
- State synchronization
- Design gallery

## Files
- `/alpha/sites/cc`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/Volumes/alpha/sites/cc`
- `/designs/index.php`

_Importance: 7 · Confidence: 1_
