---
type: Error
title: Terminal command blocked by security policy
description: Attempted destructive cleanup in root directory
resource: agentmemory://observation/obs_mxoogg8x_45c6766f3b3e
tags: ["security policy", "command execution safety", "single-query mode", "destructive commands", "error"]
timestamp: 2026-12-15T12:28:13.761779+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The agent attempted to perform a bulk deletion of directories and files in the current working directory using 'rm -rf'. The terminal tool intercepted and blocked the command due to safety restrictions regarding destructive operations in the root path during automated turns.

## Facts
- Command 'rm -rf site site2 site2-pristine live test-env __pycache__ check-admin-lib.php' was blocked.
- The block occurred because the command involved deleting files in the root path during a single-query run without user approval.
- Security policy requires 'approvals.single_query_mode: approve' in config.yaml to permit such actions in this mode.

## Concepts
- security policy
- command execution safety
- single-query mode
- destructive commands

## Files
- `site`
- `site2`
- `site2-pristine`
- `live`
- `test-env`
- `__pycache__`
- `check-admin-lib.php`
- `/tmp-check-admin-lib.php`

_Importance: 5 · Confidence: 1_
