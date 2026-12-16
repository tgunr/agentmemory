---
type: CommandRun
title: Search and inspect admin-lib.php functions
description: Remote execution via SSH to locate and read administrative logic
resource: agentmemory://observation/obs_mxoo27qe_daf7c25593e1
tags: ["PHP function mapping", "SSH remote command execution", "Admin library pattern", "Asset management logic", "commandrun"]
timestamp: 2026-12-15T12:17:09.542860+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent performed a remote inspection of the PHP administrative library using SSH. This was done to map out the available 'cc_admin' function signatures and examine the implementation details of specific asset-handling logic.

## Facts
- Executed grep to find all functions prefixed with 'cc_admin' in /alpha/sites/cc/admin/admin-lib.php
- Extracted code block between lines 360 and 430 of the same file
- The file contains many administrative helper functions including auth, CSRF, and data management
- Code snippet shows logic for handling different source types: category photos, epoxy photos, page images, directory images, and manifests
- Manifest path identified: /beta/design/PanelWebcache/manifest.json

## Concepts
- PHP function mapping
- SSH remote command execution
- Admin library pattern
- Asset management logic

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/beta/design/PanelWebcache/manifest.json`

_Importance: 5 · Confidence: 1_
