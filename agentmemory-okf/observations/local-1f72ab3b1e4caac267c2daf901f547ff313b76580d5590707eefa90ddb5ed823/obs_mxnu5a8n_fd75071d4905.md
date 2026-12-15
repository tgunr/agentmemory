---
type: CommandRun
title: Backup index.php files locally and remotely
description: Creating snapshots of design files via terminal
resource: agentmemory://observation/obs_mxnu5a8n_fd75071d4905
tags: ["file backup", "checksum verification", "remote backup via SSH", "shasum", "commandrun"]
timestamp: 2026-12-14T22:19:44.279007+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

The user executed a multi-part command to backup index.php to a temporary directory both on the local volume and a remote server. This ensures a recovery point exists before any potential modifications to the design files.

## Facts
- Created a local backup of /Volumes/alpha/sites/cc/designs/index.php to /tmp/index.php.bak-20261214161944
- Verified file integrity using shasum -a 256; both local and volume files match (083d40dd...)
- Performed remote backup on 10.1.2.1 via SSH, copying the file to /tmp/index.php.bak-20261214161944
- Local file size is 36057 bytes

## Concepts
- file backup
- checksum verification
- remote backup via SSH
- shasum

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/tmp/index.php.bak-20261214161944`

_Importance: 5 · Confidence: 1_
