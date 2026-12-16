---
type: CommandRun
title: Sync local files to remote host via rsync
description: Transferring test directory contents to 10.1.2.1
resource: agentmemory://observation/obs_mxorhb4h_8e041d5605a0
tags: ["rsync", "file synchronization", "remote file system", "security exclusion", "commandrun"]
timestamp: 2026-12-15T13:52:52.625661+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 4
confidence: 1
---
# Summary

The user synchronized a local test directory to a remote server at 10.1.2.1 using rsync. A verification step via SSH confirmed the remote file structure, ensuring sensitive tokens were not transferred.

## Facts
- Command used: rsync -a --exclude tokens.json ./ root@10.1.2.1:/tmp/cc-reset-test/
- The tokens.json file was explicitly excluded from the transfer
- Remote directory structure verified via ssh ls -R
- Files transferred include admin, auth, and reset-password directories

## Concepts
- rsync
- file synchronization
- remote file system
- security exclusion

## Files
- `/tmp/cc-reset-test/admin/login.php`
- `/tmp/cc-reset-test/admin/reset-password.js`
- `/tmp/cc-reset-test/auth/index.php`

_Importance: 4 · Confidence: 1_
