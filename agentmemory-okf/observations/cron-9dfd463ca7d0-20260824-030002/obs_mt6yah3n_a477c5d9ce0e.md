---
type: Error
title: File read blocked by path restriction on /tmp/okf-run.log
description: post_tool_call hook for mcp__desktop_commander__read_file
resource: agentmemory://observation/obs_mt6yah3n_a477c5d9ce0e
tags: ["file path restriction", "MCP desktop commander sandbox", "allowed directory list", "error"]
timestamp: 2026-08-24T08:04:50.565156+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 2
confidence: 1
---
# Summary

The read_file tool was invoked to access /tmp/okf-run.log, but the MCP desktop commander sandbox rejected the path because /tmp is outside the permitted directories (/Volumes, /Users/davec). No log content was retrieved, indicating the target file may need to be relocated to an allowed directory before it can be read.

## Facts
- Attempted to read /tmp/okf-run.log via mcp__desktop_commander__read_file
- Error returned: Path not allowed: /tmp/okf-run.log
- Allowed directories: /Volumes, /Users/davec
- Timestamp: 2026-08-24T08:04:50.565156+00:00

## Concepts
- file path restriction
- MCP desktop commander sandbox
- allowed directory list

## Files
- `/tmp/okf-run.log`

_Importance: 2 · Confidence: 1_
