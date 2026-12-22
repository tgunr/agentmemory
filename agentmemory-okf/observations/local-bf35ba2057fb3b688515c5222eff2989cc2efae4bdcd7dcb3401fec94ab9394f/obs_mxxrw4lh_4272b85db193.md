---
type: CommandRun
title: Query TCC.db for freefall entries failed
description: macOS TCC database access denied
resource: agentmemory://observation/obs_mxxrw4lh_4272b85db193
tags: ["macOS TCC database", "SQLite", "System Integrity Protection", "commandrun"]
timestamp: 2026-12-21T21:14:19.589222+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 3
confidence: 1
---
# Summary

The agent attempted to read macOS TCC.db to find authorization records for the Freefall app, but the database could not be opened, likely due to macOS System Integrity Protection or TCC permissions protecting the database file.

## Facts
- Command attempted to query /Users/davec/Library/Application Support/com.apple.TCC/TCC.db
- SQL query searched for clients matching '%freefall%' or '%Freefall%'
- Error: unable to open database file
- Tool: terminal, call ID call_85f24d1632c4
- Duration: 1608ms, exit code 0

## Concepts
- macOS TCC database
- SQLite
- System Integrity Protection

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 3 · Confidence: 1_
