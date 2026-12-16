---
type: CommandRun
title: Verify integrity and configuration of CC sites
description: Remote MD5 checksums and grep for configuration constants via SSH
resource: agentmemory://observation/obs_mxoob8k3_c0bca0156d1c
tags: ["file integrity verification", "remote command execution", "md5sum", "configuration grep", "commandrun"]
timestamp: 2026-12-15T12:24:10.515811+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

Executed a combined command to check local service status and remotely verify file integrity/configuration on host 10.1.2.1. This establishes the current state of the CC design files and their manifest path configuration.

## Facts
- Local helper service on port 8765 is stopped.
- MD5 hashes generated for: /alpha/sites/cc/designs/index.php, /alpha/sites/cc/admin/admin-lib.php, /alpha/sites/cc/admin/designs-paths.php, /alpha/sites/cc/admin/reveal-in-finder.js.
- The constant 'cc_designs_manifest_path' was found 1 time in index.php and 3 times in admin-lib.php.

## Concepts
- file integrity verification
- remote command execution
- md5sum
- configuration grep

## Files
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/designs-paths.php`
- `/alpha/sites/cc/admin/reveal-in-finder.js`

_Importance: 5 · Confidence: 1_
