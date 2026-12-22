---
type: FileRead
title: Read cron profile directory contents
description: /Users/davec/.hermes/profiles/desktop/cron
resource: agentmemory://observation/obs_mxvvmv1m_4119b03fe2a5
tags: ["cron scheduler", "profile directory", "lock files", "executions.db", "fileread"]
timestamp: 2026-12-20T13:23:33.416626+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 2
confidence: 1
---
# Summary

Read the cron profile directory to inspect its structure. The directory holds an output subdirectory, two lock files, an executions database, and heartbeat/timestamp files used by the cron scheduler.

## Facts
- Directory contains 6 entries: 1 subdirectory (output/) and 5 files
- Files include .jobs.lock, .tick.lock, executions.db (24576 bytes), ticker_heartbeat (23 bytes), ticker_last_success (18 bytes)
- executions.db was modified at 2026-12-20 04:35; lock files and heartbeat files modified at 07:23

## Concepts
- cron scheduler
- profile directory
- lock files
- executions.db

## Files
- `/Users/davec/.hermes/profiles/desktop/cron`

_Importance: 2 · Confidence: 1_
