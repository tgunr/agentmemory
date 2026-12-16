---
type: FileRead
title: Read design path resolution library
description: Analyzing cc_designs utility functions
resource: agentmemory://observation/obs_mxoo7oim_7bda62ec7e66
tags: ["path resolution", "single source of truth", "environment variable configuration", "lexical path normalization", "PHP utility library", "fileread"]
timestamp: 2026-12-15T12:21:24.574527+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 7
confidence: 1
---
# Summary

The user read a PHP utility library responsible for resolving design file paths across different environments (Linux server vs. Mac Samba mount). This library is a critical dependency for ensuring consistent pathing for design assets and manifests.

## Facts
- Establishes a single source of truth for design library paths via cc_designs_root() and cc_designs_manifest_path().
- Default server root is /beta/design/Laser/Panels/Categories.
- Default manifest location is derived from the root: [lib]/PanelWebcache/manifest.json.
- Supports environment variable overrides: CC_DESIGNS_ROOT and CC_DESIGNS_MANIFEST.
- Implements lexical path normalization (cc_designs_normpath) and item ID parsing (cc_designs_parse_item_id) using pipe-delimited strings (Category|subdir|file).
- The library prevents direct web access via SCRIPT_FILENAME check and .htaccess.

## Concepts
- path resolution
- single source of truth
- environment variable configuration
- lexical path normalization
- PHP utility library

## Files
- `cc_designs_manifest_path (inferred path based on content)`

_Importance: 7 · Confidence: 1_
