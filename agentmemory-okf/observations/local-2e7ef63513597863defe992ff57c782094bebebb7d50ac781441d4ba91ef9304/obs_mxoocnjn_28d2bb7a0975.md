---
type: CommandRun
title: Patch apply_actions_popup.py for surrogateescape encoding
description: Fixing potential encoding errors during file processing
resource: agentmemory://observation/obs_mxoocnjn_28d2bb7a0975
tags: ["surrogateescape", "encoding error handling", "Python file I/O", "commandrun"]
timestamp: 2026-12-15T12:25:16.595032+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 6
confidence: 1
---
# Summary

The script apply_actions_popup.py was patched to use 'surrogateescape' error handling to prevent crashes when encountering non-UTF-8 bytes. A dry-run was performed to verify the patch and preview intended changes to site2.

## Facts
- Replaced path.read_text(encoding='utf-8') with path.read_bytes().decode('utf-8', 'surrogateescape')
- Replaced .encode('utf-8') with .encode('utf-8', 'surrogateescape')
- Patched 7 occurrences in apply_actions_popup.py
- Dry-run identified 4 files in site2 that would be modified: site2/admin/actions-popup.js, site2/admin/admin-lib.php, site2/designs/index.php, and site2/admin/edit-bar.js

## Concepts
- surrogateescape
- encoding error handling
- Python file I/O

## Files
- `apply_actions_popup.py`
- `site2/admin/actions-popup.js`
- `site2/admin/admin-lib.php`
- `site2/designs/index.php`
- `site2/admin/edit-bar.js`

_Importance: 6 · Confidence: 1_
