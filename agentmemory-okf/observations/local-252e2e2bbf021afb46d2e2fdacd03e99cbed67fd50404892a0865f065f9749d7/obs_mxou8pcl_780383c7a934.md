---
type: Error
title: Terminal command blocked by safety policy
description: Attempted remote cleanup via SSH failed due to dangerous command flags
resource: agentmemory://observation/obs_mxou8pcl_780383c7a934
tags: ["command safety policy", "remote command execution", "find -delete safety", "error"]
timestamp: 2026-12-15T15:10:10.005337+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The agent attempted to perform a remote cleanup of a temporary directory using an SSH command containing `find -delete`. The security layer blocked the execution to prevent potentially destructive automated actions. An alternative approach that avoids the `-delete` flag is required.

## Facts
- The command used `find -delete` via SSH to clean up `/tmp/cc-e2e-2948540`
- The execution was blocked because it was running in single-query mode (-q) without user approval
- Safety policy prohibits `find -delete` in automated turns unless `approvals.single_query_mode` is configured to `approve`

## Concepts
- command safety policy
- remote command execution
- find -delete safety

_Importance: 5 · Confidence: 1_
