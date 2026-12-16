---
type: CommandRun
title: Search admin-lib.php for configuration and data paths
description: SSH command to grep sensitive patterns in remote admin library
resource: agentmemory://observation/obs_mxp34yq9_f85c107dba64
tags: ["environment variables", "PHP file operations", "JSON storage", "audit logging", "commandrun"]
timestamp: 2026-12-15T19:19:12.081802+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 6
confidence: 1
---
# Summary

Executed a remote grep via SSH on admin-lib.php to identify how configuration and data directories are managed. The output reveals the use of environment variables for configuration and specific JSON files for storing login attempts and marks.

## Facts
- CC_ADMIN_CONFIG and CC_ADMIN_DATA_DIR are retrieved via getenv()
- cc_admin_data_dir() function determines the base data directory
- Login attempts are stored in cc_admin_attempts_path() which points to login-attempts.json
- Audit logs are written to $dir . '/audit.log' using FILE_APPEND
- Marks are stored in marks.json

## Concepts
- environment variables
- PHP file operations
- JSON storage
- audit logging

## Files
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 6 · Confidence: 1_
