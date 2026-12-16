---
type: CommandRun
title: Search for password reset configuration and paths
description: Investigating CC_RESET_PAGE_PATH and reset-password implementation via SSH
resource: agentmemory://observation/obs_mxosws1y_c89c017f9fe3
tags: ["password reset flow", "rate limiting", "environment variable configuration", "audit logging", "PHP authentication library", "commandrun"]
timestamp: 2026-12-15T14:32:54.022298+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The command performed a remote search via SSH to locate password reset configuration and logic. It identified how the reset page path is determined via environment variables and discovered the relevant authentication library and admin management files.

## Facts
- CC_RESET_PAGE_PATH environment variable controls the reset page path; defaults to '/admin/reset-password.php'
- auth/auth-lib.php handles reset logic, including rate limiting (CC_AUTH_RESET_RATE_IP_MAX = 10) and auditing
- The reset page is located at reset-password/index.php (md5: b485d984260b99b4e1d86e61f2657965)
- Admin directory /alpha/sites/cc-admin/ contains reset-related JSON files: reset-throttle.json and reset-tokens.json

## Concepts
- password reset flow
- rate limiting
- environment variable configuration
- audit logging
- PHP authentication library

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/reset-password/index.php`
- `/alpha/sites/cc-admin/reset-throttle.json`
- `/alpha/sites/cc-admin/reset-tokens.json`

_Importance: 5 · Confidence: 1_
