---
type: CommandRun
title: himalaya email search command failed due to malformed query
description: terminal tool executed /opt/homebrew/bin/himalaya envelope search
resource: agentmemory://observation/obs_my00udi9_3c32f02b7fd1
tags: ["himalaya", "email CLI", "command line argument parsing", "commandrun"]
timestamp: 2026-12-23T11:00:26.721616+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 5
confidence: 1
---
# Summary

A Himalaya email search command failed because `--account default` was placed inside the single-quoted search query string rather than passed as a separate flag. The parser treated `--account` as part of the query and errored on the `-` character, suggesting the flag must be positioned outside the quoted search expression.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search 'not flag seen' --account default 2>&1 | head -30
- Tool: terminal, task_id: cron:4146a8cc1cca:2ffceb83d2ca4e67960bc9bea6583cd7, turn_id local-9b16f42e...
- Error: cannot parse search emails query `not flag seen --account default`, found `-` expected space between filters
- Root cause: --account default is inside the quoted search query instead of a separate CLI argument
- Exit code 0 from head pipe, but himalaya emitted parse error to stderr

## Concepts
- himalaya
- email CLI
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
