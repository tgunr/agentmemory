---
type: CommandRun
title: System Discovery: Apache Config and File Path Mapping
description: Investigating panel rendering and cache architecture via SSH
resource: agentmemory://observation/obs_mx90kpys_b398a386ea6b
tags: ["Apache Alias", "render cache", "virtual host configuration", "filesystem mapping", "Python venv", "commandrun"]
timestamp: 2026-12-04T13:23:09.556114+00:00
source: agentmemory
session_id: 20261204_072028_f252ec
importance: 6
confidence: 1
---
# Summary

The command performed remote diagnostics on the server to map the relationship between the webroot and the design cache. It confirmed that the site uses an Apache Alias to serve rendered panel previews directly from a /beta directory rather than the main webroot.

## Facts
- Apache Alias: /panels is mapped to /beta/design/PanelWebcache
- Webroot: /alpha/sites/cc
- Render cache is served live from /beta; design files are not copied into webroot
- Python environment: 3.13.5 in /opt/panelrender-venv/bin/python
- Python dependencies: matplotlib 3.11.2, ezdxf 1.4.5, PIL 13.0.0
- PHP version: PHP 8.2 via unix socket

## Concepts
- Apache Alias
- render cache
- virtual host configuration
- filesystem mapping
- Python venv

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc/designs/index.php`
- `/beta/design/PanelWebcache/manifest.json`

_Importance: 6 · Confidence: 1_
