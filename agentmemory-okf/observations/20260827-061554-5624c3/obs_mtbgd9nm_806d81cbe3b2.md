---
type: CommandRun
title: Failed glob expansion for backup download files
description: Terminal command attempted to list matching download files
resource: agentmemory://observation/obs_mtbgd9nm_806d81cbe3b2
tags: ["shell glob pattern matching", "file listing", "commandrun"]
timestamp: 2026-08-27T11:41:58.591062+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

The agent attempted to list backup download files using a shell glob pattern in /Users/davec/Downloads, but no files matched the bk_download* pattern. The command produced a "No such file or directory" message despite reporting exit code 0.

## Facts
- Command executed: ls -la /Users/davec/Downloads/bk_download*
- Shell output: ls: /Users/davec/Downloads/bk_download*: No such file or directory
- Reported exit code: 0
- Error field: null

## Concepts
- shell glob pattern matching
- file listing

## Files
- `/Users/davec/Downloads/bk_download*`

_Importance: 2 · Confidence: 1_
