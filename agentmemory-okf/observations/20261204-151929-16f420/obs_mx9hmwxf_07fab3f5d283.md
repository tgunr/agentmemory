---
type: discovery
title: System Inspection: panelrender service and Apache configuration
description: Remote investigation of panel rendering pipeline and web server settings
resource: agentmemory://observation/obs_mx9hmwxf_07fab3f5d283
tags: ["systemd timer", "Apache Alias", "VirtualHost", "render cache", "panelrender.service", "discovery"]
timestamp: 2026-12-04T21:20:45.363313+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 6
confidence: 1
---
# Summary

The user performed a remote inspection via SSH to understand how panel previews are rendered and served. They examined the systemd service/timer, the Apache VirtualHost for carltoncrafted.com, and the content of a JSON state file used by the rendering engine.

## Facts
- panelrender.service is a systemd oneshot service that runs /opt/panelrender/render_panels.py
- panelrender.timer triggers the service hourly
- Apache alias /panels maps to /beta/design/PanelWebcache
- The /beta/design/PanelWebcache/source directory is explicitly denied access via Apache config
- .render-state.json contains a dictionary mapping file paths (e.g., 'Art_Nouveau/1149.dxf') to metadata arrays

## Concepts
- systemd timer
- Apache Alias
- VirtualHost
- render cache
- panelrender.service

## Files
- `/etc/systemd/system/panelrender.service`
- `/etc/systemd/system/panelrender.timer`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/beta/design/PanelWebcache/.render-state.json`

_Importance: 6 · Confidence: 1_
