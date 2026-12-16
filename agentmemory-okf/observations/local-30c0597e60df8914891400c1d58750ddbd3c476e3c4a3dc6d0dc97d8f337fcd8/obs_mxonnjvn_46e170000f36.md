---
type: CommandRun
title: Verify remote file integrity and local mount
description: Comparing local and remote versions of index.php
resource: agentmemory://observation/obs_mxonnjvn_46e170000f36
tags: ["file integrity", "SHA256 checksum", "remote file verification", "SSH", "commandrun"]
timestamp: 2026-12-15T12:05:45.443341+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 4
confidence: 1
---
# Summary

The command verified the existence and metadata of index.php on both the local mounted volume and the remote server via SSH. The file sizes match, providing a baseline for integrity checks between the local and remote environments.

## Facts
- Local file: /Volumes/alpha/sites/cc/designs/index.php (53019 bytes, permissions -rwx------@)
- Remote file: /alpha/sites/cc/designs/index.php (53019 bytes, permissions -rw-rw-r--)
- Remote SHA256 checksum: 409a09c286d5da2310aada52d83d32d4f782492bdae24efe1910980d3389a263
- Remote line count: 837

## Concepts
- file integrity
- SHA256 checksum
- remote file verification
- SSH

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
