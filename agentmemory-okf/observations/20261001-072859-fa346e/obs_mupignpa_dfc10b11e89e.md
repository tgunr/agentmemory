---
type: Search
title: PrusaSlicer Plugin API documentation found
description: web_search for PrusaSlicer plugin system documentation on GitHub
resource: agentmemory://observation/obs_mupignpa_dfc10b11e89e
tags: ["PrusaSlicer Plugin API", "Lua plugins", "manifest.json", "PrusaSlicer プラグインシステム", "search"]
timestamp: 2026-10-01T12:29:04.889726+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A web search returned the official PrusaSlicer Plugin API documentation on GitHub. The API is Lua-based, organized into plugin bundles with manifest.json metadata and .lua plugin files that expose an info table and execute() function. Distribution requires RSA-signed zip files. This matters because it establishes how custom plugins can extend PrusaSlicer functionality.

## Facts
- PrusaSlicer Plugin API doc is at https://github.com/prusa3d/PrusaSlicer/blob/master/doc/Plugin_API.md
- Plugins are grouped into plugin bundles (directories) containing manifest.json metadata and one or more .lua plugin files
- manifest.json required fields: id, name, license, min_slicer_version, version, author, required_apis
- Each plugin .lua file must define an info table and an execute(params) function
- Plugin params support types: float, int, bool
- Plugins are distributed as signed zip files using RSA key pairs (author public/private .pem files)
- Only project.plugin type is currently allowed for plugins

## Concepts
- PrusaSlicer Plugin API
- Lua plugins
- manifest.json
- PrusaSlicer プラグインシステム

## Files
- `https://github.com/prusa3d/PrusaSlicer/blob/master/doc/Plugin_API.md`

_Importance: 5 · Confidence: 1_
