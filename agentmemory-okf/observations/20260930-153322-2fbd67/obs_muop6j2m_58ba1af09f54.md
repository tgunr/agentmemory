---
type: CommandRun
title: Git status timeout and zero file count in imgtagplus repo
description: Repository diagnostics run in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muop6j2m_58ba1af09f54
tags: ["git status performance", "repository lock contention", "MCP server git", "worktree file enumeration", "commandrun"]
timestamp: 2026-09-30T22:49:23.467361+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

Diagnostics in the imgtagplus repository showed git status --porcelain hanging even with untracked files disabled, timing out at 30 seconds (rc=124), indicating possible repository corruption or lock contention. Several mcp-server-git and uv tool processes were running concurrently. The file enumeration via find returned 0 files despite only excluding node_modules, which is unexpected for a populated project.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus
- Multiple mcp-server-git and uv tool processes were active
- git -c status.showUntrackedFiles=no status --porcelain timed out at 30s with rc=124
- find . -not -path "./node_modules/*" -print0 | wc -l returned 0 files
- find command completed in 0.164s

## Concepts
- git status performance
- repository lock contention
- MCP server git
- worktree file enumeration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 5 · Confidence: 1_
