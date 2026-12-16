---
type: FileRead
title: Read designs-paths.php
description: Inspection of the designs library path management system
resource: agentmemory://observation/obs_mxoqns0d_d566d99089cf
tags: ["path resolution", "single source of truth", "environment variables", "path normalization", "PHP utility functions", "fileread"]
timestamp: 2026-12-15T13:29:54.829031+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

Read the central configuration file for managing design asset paths. This file contains the logic for resolving item IDs (pipe-delimited strings) into absolute filesystem paths and managing the manifest location.

## Facts
- The file acts as a "Single Source of Truth" for designs library paths.
- Default design root is /beta/design/Laser/Panels/Categories.
- Manifest path is derived from the root: <lib>/PanelWebcache/manifest.json.
- Paths can be overridden via CC_DESIGNS_ROOT and CC_DESIGNS_MANIFEST environment variables.
- Includes utility functions: cc_designs_root(), cc_designs_manifest_path(), cc_designs_normpath(), and cc_designs_parse_item_id().

## Concepts
- path resolution
- single source of truth
- environment variables
- path normalization
- PHP utility functions

## Files
- `/Volumes/alpha/sites/cc/admin/designs-paths.php`

_Importance: 6 · Confidence: 1_
