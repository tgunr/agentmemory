---
type: CommandRun
title: Explore design path logic and design-related code
description: SSH investigation of /alpha/sites/cc/admin/ directory
resource: agentmemory://observation/obs_mxoobf9t_f23277229aac
tags: ["path normalization", "environment variables", "single source of truth", "PHP path resolution", "Linux filesystem structure", "commandrun"]
timestamp: 2026-12-15T12:24:19.217889+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

The agent executed a remote command via SSH to list files in the admin directory, inspect the design path configuration, and search for specific design-related strings across multiple files. This was done to understand how design paths are resolved and how design selection is implemented in the codebase.

## Facts
- Found `designs-paths.php` which serves as the single source of truth for design library paths.
- `cc_designs_root()` defaults to `/beta/design/Laser/Panels/Categories` unless overridden by `CC_DESIGNS_ROOT` env var.
- `cc_designs_manifest_path()` derives the manifest location from the root, typically `/beta/PanelWebcache/manifest.json`.
- The system includes path normalization logic (`cc_designs_normpath`) to resolve Unix paths textually.
- Files in `/alpha/sites/cc/admin/` include `admin-lib.php`, `admin-ui.php`, and `design-selection.js`.

## Concepts
- path normalization
- environment variables
- single source of truth
- PHP path resolution
- Linux filesystem structure

## Files
- `/alpha/sites/cc/admin/designs-paths.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/admin/edit-bar.js`

_Importance: 5 · Confidence: 1_
