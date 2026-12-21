---
type: Search
title: carltoncrafted-website skill documentation retrieved
description: skill_view returned maintenance guide for carltoncrafted.com
resource: agentmemory://observation/obs_mxf1te16_58c48f0cd80a
tags: ["carltoncrafted website maintenance", "Apache virtual host", "Samba mount", "design gallery preview mode", "PHP deployment", "search"]
timestamp: 2026-12-08T18:44:30.666789+00:00
source: agentmemory
session_id: local-928fbe6075ffb2e97fbcb7ceebe21f6140aaec2278e549395ac84fa8a7a481ea
importance: 5
confidence: 1
---
# Summary

A skill_view call returned the carltoncrafted-website skill documentation describing maintenance of carltoncrafted.com. It identifies the production docroot on pve.local, warns against editing the legacy RapidWeaver site at /www/html/cc, and documents the design gallery's preview mode state management across three UI elements plus git-untracked file handling.

## Facts
- Skill name: carltoncrafted-website, version 1.0.0, author hermes-curator
- Production docroot: pve.local /alpha/sites/cc; Apache vhost /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf
- Samba mount: /Volumes/alpha/sites/cc; SSH: ssh root@10.1.2.1 (root only)
- /www/html/cc on pve is the OLD RapidWeaver site and NOT the docroot
- Design library: pve /beta/design/Laser/Panels/Categories, mounted /Volumes/design
- Design gallery is /designs/index.php (~600 lines, self-contained PHP)
- Preview-mode state lives in THREE places: grid radios, dialog radios, hidden select #previewMode
- Gallery files untracked in git; copy to /tmp before editing
- Related skills: samba-mount-access, browser-authentication

## Concepts
- carltoncrafted website maintenance
- Apache virtual host
- Samba mount
- design gallery preview mode
- PHP deployment

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc`
- `/designs/index.php`

_Importance: 5 · Confidence: 1_
