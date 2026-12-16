---
type: CommandRun
title: Deploy PHP files via SCP and verify syntax
description: Transferring admin-lib and index files to remote host
resource: agentmemory://observation/obs_mxoocxkx_7f836005549f
tags: ["SCP deployment", "PHP linting", "File integrity verification", "SHA256 checksum", "commandrun"]
timestamp: 2026-12-15T12:25:29.601185+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user executed a complex command to SCP two PHP files to a remote server, performed remote linting to ensure code integrity, and verified local file hashes. This ensures the deployed code is syntactically correct and matches expected versions.

## Facts
- Copied site2/admin/admin-lib.php to root@10.1.2.1:/tmp/cc-actions-admin-lib2.php
- Copied site2/designs/index.php to root@10.1.2.1:/tmp/cc-actions-designs2.php
- Remote syntax check (php -l) passed for both files
- SHA256 checksum for actions-popup.js and site2/admin/actions-popup.js is f2c5c5a7caa5532ccb191e7c84b11fde6f80fd2450159e3517c653d741a1118a

## Concepts
- SCP deployment
- PHP linting
- File integrity verification
- SHA256 checksum

## Files
- `site2/admin/admin-lib.php`
- `site2/designs/index.php`
- `actions-popup.js`
- `site2/admin/actions-popup.js`

_Importance: 5 · Confidence: 1_
