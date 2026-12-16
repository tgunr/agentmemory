---
type: CommandRun
title: Inspect auth-lib.php for password handling
description: Searching for password_hash and cc_auth_write_password_hash implementation
resource: agentmemory://observation/obs_mxothx56_821199ee4d40
tags: ["bcrypt hashing", "atomic file writes", "PHP configuration management", "credential storage", "commandrun"]
timestamp: 2026-12-15T14:49:20.394018+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 6
confidence: 1
---
# Summary

The user executed a remote SSH command to grep for password-related logic and read specific lines in `/alpha/sites/cc/auth/auth-lib.php`. This revealed how the system stores admin password hashes via `cc_auth_write_password_hash`.

## Facts
- The function `cc_auth_write_password_hash` writes credentials to a file location determined by `cc_admin_config_path()`
- The config file contains a bcrypt hash and lives outside the webroot
- The implementation uses a temporary file with `file_put_contents` and `rename` to ensure atomic writes
- Permissions on the temporary file are set to 0640

## Concepts
- bcrypt hashing
- atomic file writes
- PHP configuration management
- credential storage

## Files
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_
