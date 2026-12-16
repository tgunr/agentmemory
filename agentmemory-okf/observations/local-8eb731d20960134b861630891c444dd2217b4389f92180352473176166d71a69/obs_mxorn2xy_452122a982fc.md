---
type: CommandRun
title: Investigate Apache vhost and panel directory mappings
description: Remote SSH command execution to inspect configuration and filesystem
resource: agentmemory://observation/obs_mxorn2xy_452122a982fc
tags: ["Apache vhost configuration", "Alias directive", "DocumentRoot", "Directory mapping", "commandrun"]
timestamp: 2026-12-15T13:57:21.958521+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

The user executed a multi-part shell command via SSH to determine where the /panels URL path points. The results confirm that /panels is an alias for /beta/design/PanelWebcache and that the expected sub-directory in the DocumentRoot is missing.

## Facts
- Apache DocumentRoot for carltoncrafted.com is /alpha/sites/cc
- Alias /panels is mapped to /beta/design/PanelWebcache
- The directory /alpha/sites/cc/panels does not exist
- /beta/design/PanelWebcache/thumbs exists

## Concepts
- Apache vhost configuration
- Alias directive
- DocumentRoot
- Directory mapping

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/beta/design/PanelWebcache`
- `/alpha/sites/cc`

_Importance: 5 · Confidence: 1_
