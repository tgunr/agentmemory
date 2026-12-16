---
type: CommandRun
title: Search for manifest and PanelWebcache usage
description: Grep results for design manifest logic in stage files
resource: agentmemory://observation/obs_mxoo88cz_dc52d50670db
tags: ["JSON manifest", "render cache", "Apache Alias", "PanelWebcache", "commandrun"]
timestamp: 2026-12-15T12:21:50.291276+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent searched for references to "MANIFEST" and "PanelWebcache" to understand how design files are indexed. The results reveal a system that reads a JSON manifest from a cache directory rather than scanning the webroot directly.

## Facts
- Manifest file path is /beta/design/PanelWebcache/manifest.json
- stage/designs-index.php uses $MANIFEST to load design categories via json_decode
- stage/admin-lib.php handles 'manifest' type sources for the Panel design library
- Thumbnails are served via Apache Alias to /panels, not copied to webroot

## Concepts
- JSON manifest
- render cache
- Apache Alias
- PanelWebcache

## Files
- `stage/designs-index.php`
- `stage/admin-lib.php`

_Importance: 5 · Confidence: 1_
