---
type: CommandRun
title: Search for bk_download files under /Users/davec
description: Terminal find command to locate case-insensitive matches within maxdepth 4
resource: agentmemory://observation/obs_mtbgels9_80e3e8d51c41
tags: ["find command", "file search", "shell exit codes", "commandrun"]
timestamp: 2026-08-27T11:43:01.051027+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

A find command was executed to locate files matching bk_download* within four directory levels of /Users/davec. The command returned exit code 255 with no stdout output, indicating either a failure or no matches, but the exact cause is obscured because stderr was suppressed.

## Facts
- Command: find /Users/davec -maxdepth 4 -type f -iname 'bk_download*' 2>/dev/null
- Exit code: 255
- Stdout output: empty
- stderr redirected to /dev/null, so error details are not visible
- Search scope: regular files only, max depth 4, case-insensitive name pattern bk_download*

## Concepts
- find command
- file search
- shell exit codes

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
