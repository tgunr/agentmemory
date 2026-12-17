---
type: discovery
title: Inspect PanelWebcache and Design Source
description: Analyzing manifest structure and PHP implementation
resource: agentmemory://observation/obs_mx90ihwl_c17d67dd4abb
tags: ["JSON manifest", "Apache Alias", "PHP file handling", "Web cache architecture", "discovery"]
timestamp: 2026-12-04T13:21:25.797452+00:00
source: agentmemory
session_id: 20261204_072029_8e587a
importance: 6
confidence: 1
---
# Summary

Investigated the backend cache structure and the PHP logic used to serve design panels. Confirmed that the manifest file is located outside the webroot and that assets are served via an Apache alias.

## Facts
- Cache directory is located at /beta/design/PanelWebcache
- manifest.json contains keys: 'generated', 'rendered', 'failures', 'categories'
- The manifest includes nested design objects with 'thumb' and 'download' paths
- PHP implementation at /alpha/sites/cc/designs/index.php reads the manifest directly from /beta/design/PanelWebcache/manifest.json
- Thumbnails and sources are served via Apache Alias mapped to /panels

## Concepts
- JSON manifest
- Apache Alias
- PHP file handling
- Web cache architecture

## Files
- `/beta/design/PanelWebcache/manifest.json`
- `/alpha/sites/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
