---
type: CommandRun
title: Queried BetterTouchTool AI activity SQLite database
description: Inspected tasks, attempts, and results tables in activity.sqlite
resource: agentmemory://observation/obs_mwcmkwwd_0d6d372de064
tags: ["SQLite database", "BetterTouchTool AI activity", "provider_error", "authentication token invalid", "commandrun"]
timestamp: 2026-11-11T21:22:46.280992+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 queries against BetterTouchTool's AI activity database to inspect recent tasks, attempts, and results. The output revealed multiple finished chat tasks whose latest attempts failed with provider_error due to invalid authentication tokens, indicating a sign-in issue with the LLM provider. The results section appeared empty.

## Facts
- Database path: ~/Library/Application Support/BetterTouchTool/AI/Activity/activity.sqlite
- Tasks table shows chat-origin tasks with lifecycle "finished", assistant identifiers "Kilo" and "6F64EF11-A292-4500-A260-6EA1690231E1"
- Attempts table shows provider_error failures with message "Your authentication token is invalid. Please sign in again." and terminal reason "failed"
- Process epoch across attempts: 69972B14-F76A-484F-8D02-C2943295C4E8
- Results query returned no visible output
- Exit code was 0, no error

## Concepts
- SQLite database
- BetterTouchTool AI activity
- provider_error
- authentication token invalid

## Files
- `~/Library/Application Support/BetterTouchTool/AI/Activity/activity.sqlite`

_Importance: 5 · Confidence: 1_
