---
type: CommandRun
title: Fetch and inspect admin-lib.php
description: Transferring file via SCP and searching for design paths
resource: agentmemory://observation/obs_mxoo92oh_e7cda32c20dd
tags: ["SCP file transfer", "PHP path configuration", "PanelWebcache", "manifestPath", "commandrun"]
timestamp: 2026-12-15T12:22:29.585918+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 4
confidence: 1
---
# Summary

The agent used SCP to pull a library file from a remote server and performed a grep to identify hardcoded paths related to PanelWebcache and manifest files. This establishes the current path configurations for the administration library.

## Facts
- File transferred from root@10.1.2.1:/alpha/sites/cc/admin/admin-lib.php to stage/admin-lib.php
- MD5 hash of stage/admin-lib.php is 8feb6150c112ede894c06a0f71a008b9
- Line 293: $map uses '/beta/design/PanelWebcache/'
- Line 387: $manifestPath is set to '/beta/design/PanelWebcache/manifest.json'

## Concepts
- SCP file transfer
- PHP path configuration
- PanelWebcache
- manifestPath

## Files
- `stage/admin-lib.php`

_Importance: 4 · Confidence: 1_
