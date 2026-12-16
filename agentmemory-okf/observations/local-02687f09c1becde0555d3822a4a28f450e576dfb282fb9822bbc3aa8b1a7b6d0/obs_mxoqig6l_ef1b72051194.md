---
type: discovery
title: Skill Discovery: carltoncrafted-website
description: Detailed documentation for managing carltoncrafted.com
resource: agentmemory://observation/obs_mxoqig6l_ef1b72051194
tags: ["PHP website maintenance", "Apache vhost configuration", "Samba mount", "State synchronization", "IntersectionObserver", "discovery"]
timestamp: 2026-12-15T13:25:46.221060+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'carltoncrafted-website' skill documentation, which provides critical environment details, file paths, and deployment warnings. This includes distinguishing the live docroot from legacy RapidWeaver sites and understanding the state management for the design gallery's preview modes.

## Facts
- Production docroot is pve.local `/alpha/sites/cc`
- Apache vhost config: `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- Mac Samba mount path: `/Volumes/alpha/sites/cc`
- Design library path: pve `/beta/design/Laser/Panels/Categories` (mounted at `/Volumes/design`)
- The `/designs/index.php` file is a large self-contained PHP file (~600 lines) that is not tracked by Git
- Preview mode state is managed by three elements: a grid radio group, a dialog radio group, and a hidden select element `#previewMode`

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
