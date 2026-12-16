---
type: CommandRun
title: Attempted session revocation via SSH/PHP
description: Running remote PHP script to filter tokens and revoke sessions
resource: agentmemory://observation/obs_mxotkm8x_c1a4e238c11e
tags: ["PHP fatal error", "function redeclaration", "session revocation", "remote command execution", "commandrun"]
timestamp: 2026-12-15T14:51:26.241761+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 6
confidence: 1
---
# Summary

The agent attempted to use a remote PHP one-liner via SSH to clean up authentication tokens and revoke sessions. The operation failed due to a PHP fatal error caused by redeclaring a function when requiring two library files that share dependencies.

## Facts
- Command attempted to filter out '127.0.0.1' tokens and call cc_admin_revoke_sessions()
- PHP Fatal error occurred: Cannot redeclare function cc_admin_docroot()
- The error is caused by including both /alpha/sites/cc/auth/auth-lib.php and /alpha/sites/cc/admin/admin-lib.php, which likely overlap
- The file /alpha/sites/cc-admin/reset-tokens.json contained an empty tokens array: {"version": 1, "tokens": []}

## Concepts
- PHP fatal error
- function redeclaration
- session revocation
- remote command execution

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc-admin/reset-tokens.json`

_Importance: 6 · Confidence: 1_
