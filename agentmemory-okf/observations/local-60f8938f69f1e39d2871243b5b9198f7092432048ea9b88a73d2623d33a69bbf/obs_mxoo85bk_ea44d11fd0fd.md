---
type: CommandRun
title: Backup and download remote site files
description: SSH/SCP operations on remote host 10.1.2.1
resource: agentmemory://observation/obs_mxoo85bk_ea44d11fd0fd
tags: ["remote backup", "SSH/SCP", "file integrity verification", "MD5 checksum", "commandrun"]
timestamp: 2026-12-15T12:21:46.352443+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent performed a remote backup of specific PHP and configuration files on a production-style path, then securely copied them to a local 'stage' directory for inspection. MD5 verification confirmed that the local copies match the remote originals exactly.

## Facts
- Remote host: 10.1.2.1
- Files backed up on remote: /alpha/sites/cc/designs/index.php, /alpha/sites/cc/admin/admin-lib.php, /alpha/sites/cc/admin/.htaccess
- Files downloaded to local 'stage/' directory: designs-index.php, admin-lib.php, htaccess
- MD5 checksums verified integrity between remote and local copies

## Concepts
- remote backup
- SSH/SCP
- file integrity verification
- MD5 checksum

## Files
- `stage/designs-index.php`
- `stage/admin-lib.php`
- `stage/htaccess`

_Importance: 5 · Confidence: 1_
