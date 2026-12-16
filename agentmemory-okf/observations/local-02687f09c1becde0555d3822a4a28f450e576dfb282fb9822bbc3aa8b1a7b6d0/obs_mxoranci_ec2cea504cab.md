---
type: CommandRun
title: Verify PHP syntax and permissions via SSH
description: Remote validation of authentication directory security and syntax
resource: agentmemory://observation/obs_mxoranci_ec2cea504cab
tags: ["PHP linting", "file permissions", "remote execution", "Linux ownership", "commandrun"]
timestamp: 2026-12-15T13:47:41.874674+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

Executed a remote command via SSH to lint PHP files and verify directory ownership/permissions. The authentication files are correctly configured for the web server, while admin-lib.php retains a different owner (davec) following a patch.

## Facts
- PHP syntax checks passed for auth-lib.php, forgot-password.php, reset-password.php, and auth.test.php
- /alpha/sites/cc/auth files are owned by www-data:www-data with 644 permissions
- /alpha/sites/cc/admin/admin-lib.php is owned by davec:www-data with 664 permissions

## Concepts
- PHP linting
- file permissions
- remote execution
- Linux ownership

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/auth/forgot-password.php`
- `/alpha/sites/cc/auth/reset-password.php`
- `/alpha/sites/cc/auth/auth.test.php`
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 5 · Confidence: 1_
