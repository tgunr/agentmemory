---
type: CommandRun
title: Remote sandbox cleanup via SSH
description: Attempted to purge temporary sandbox directories on remote host
resource: agentmemory://observation/obs_mxouo9nm_9cbaf777be63
tags: ["remote command execution", "shell globbing", "recursive directory deletion", "PHP filesystem iteration", "commandrun"]
timestamp: 2026-12-15T15:22:16.162825+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 3
confidence: 1
---
# Summary

The agent attempted to clean up temporary sandbox environments on a remote server. While the PHP script successfully processed existing directories, the trailing shell glob for manual sandboxes failed because no files matched the pattern, causing the overall command to exit with an error.

## Facts
- Command executed via SSH to root@10.1.2.1
- Used PHP to recursively delete directories matching /tmp/cc-e2e-* and /tmp/cc-manual-*
- The command returned exit code 1 because no matches were found for /tmp/cc-manual-*
- The PHP cleanup logic itself reported "sandboxes cleaned"

## Concepts
- remote command execution
- shell globbing
- recursive directory deletion
- PHP filesystem iteration

## Files
- `/tmp/cc-e2e-*`
- `/tmp/cc-manual-*`

_Importance: 3 · Confidence: 1_
