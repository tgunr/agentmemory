---
type: file_edit
title: Update designs root documentation and implementation details
description: Refining the source of truth documentation in admin-lib-merged.php
resource: agentmemory://observation/obs_mxooc39z_3bedc3057551
tags: ["Single source of truth", "Path resolution", "PHP function aliasing", "file_edit"]
timestamp: 2026-12-15T12:24:50.327794+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

Updated the comments in admin-lib-merged.php to provide specific technical instructions for path resolution. This ensures developers use the centralized cc_designs_root() and cc_designs_resolve_item() functions rather than hardcoding paths.

## Facts
- The single source of truth for the designs root is explicitly identified as cc_designs_root() in designs-paths.php.
- Records use absolute 'path' and relative 'rel_path' properties.
- Path resolution and validation must use cc_designs_resolve_item().
- cc_admin_designs_root() in admin-lib-merged.php acts as a name alias for existing callers.

## Concepts
- Single source of truth
- Path resolution
- PHP function aliasing

## Files
- `work/admin-lib-merged.php`

_Importance: 5 · Confidence: 1_
