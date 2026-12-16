---
type: FileRead
title: Read work/admin-lib-merged.php
description: Examining designs root path resolution logic
resource: agentmemory://observation/obs_mxooby8a_b1a0060508d0
tags: ["path resolution", "single source of truth", "PHP", "admin library", "fileread"]
timestamp: 2026-12-15T12:24:43.786224+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 4
confidence: 1
---
# Summary

The agent read a segment of the admin library file to understand how design paths are resolved. It identified that paths should not be hardcoded but resolved through a single source of truth in `designs-paths.php`.

## Facts
- File contains a function `cc_admin_designs_root()` which acts as an alias for `cc_designs_root()`.
- The file documentation specifies that `cc_designs_root()` in `designs-paths.php` is the single source of truth for the designs root.
- The Finder-reveal utility (t_a8e6443f) depends on this centralized path resolution.

## Concepts
- path resolution
- single source of truth
- PHP
- admin library

## Files
- `work/admin-lib-merged.php`

_Importance: 4 · Confidence: 1_
