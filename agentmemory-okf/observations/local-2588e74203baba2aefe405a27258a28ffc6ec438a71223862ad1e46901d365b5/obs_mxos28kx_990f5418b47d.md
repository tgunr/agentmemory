---
type: Error
title: Write file blocked: stale content protection
description: Attempted write_file to .htaccess.auth failed
resource: agentmemory://observation/obs_mxos28kx_990f5418b47d
tags: ["stale write protection", "Apache RewriteRules", ".htaccess configuration", "file integrity safety", "error"]
timestamp: 2026-12-15T14:09:09.105578+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The agent attempted to overwrite .htaccess.auth with new configuration, but the operation was blocked by a safety mechanism to prevent overwriting files with stale or unread data. The agent must first use read_file to obtain the current content or use patch for targeted edits.

## Facts
- The tool call to write_file for /Users/davec/.hermes/kanban/workspaces/t_3060a0ca/.htaccess.auth was rejected.
- Reason: The agent has not performed a full read of the existing file before attempting to overwrite it.
- The proposed content included Apache RewriteRules for clean URLs and security restrictions for auth-lib.php and mail-lib.php.

## Concepts
- stale write protection
- Apache RewriteRules
- .htaccess configuration
- file integrity safety

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/.htaccess.auth`

_Importance: 5 · Confidence: 1_
