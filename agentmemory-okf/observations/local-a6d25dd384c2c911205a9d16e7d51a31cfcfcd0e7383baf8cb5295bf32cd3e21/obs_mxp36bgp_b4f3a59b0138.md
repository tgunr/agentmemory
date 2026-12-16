---
type: CommandRun
title: Inspect admin-lib.php and configuration environment
description: Remote execution via SSH to audit admin configuration and data paths
resource: agentmemory://observation/obs_mxp36bgp_b4f3a59b0138
tags: ["PHP session management", "Environment variable configuration", "Path fallback patterns", "Session revocation", "commandrun"]
timestamp: 2026-12-15T19:20:15.241893+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 6
confidence: 1
---
# Summary

The agent executed a remote command via SSH to inspect the core administrative library and locate configuration/data directories. This reveals the fallback logic and environment variable dependencies used for managing admin sessions and sensitive file paths.

## Facts
- cc_admin_config_path() checks CC_ADMIN_CONFIG env, then /alpha/sites/cc-admin/config.php, then local config.local.php
- cc_admin_data_dir() checks CC_ADMIN_DATA_DIR env, then /alpha/sites/cc-admin, then ../admin-data
- cc_admin_revoke_sessions() scans session_save_path() for files containing 'cc_admin_user|' to force logout
- grep for CC_ADMIN_CONFIG/DATA_DIR/AUTH_DATA_DIR in apache/htaccess returned no specific matches in the provided output snippet

## Concepts
- PHP session management
- Environment variable configuration
- Path fallback patterns
- Session revocation

## Files
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 6 · Confidence: 1_
