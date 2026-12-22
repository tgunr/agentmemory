---
type: CommandRun
title: TCC accessibility database query failed
description: macOS TCC.db access attempt for user davec
resource: agentmemory://observation/obs_mxxrs1s3_b96efbd64a37
tags: ["macOS TCC (Transparency, Consent, and Control)", "SIP System Integrity Protection", "sqlite3 database access", "macOS accessibility permissions", "commandrun"]
timestamp: 2026-12-21T21:11:09.315155+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to read macOS TCC accessibility permissions via sqlite3 but could not open the TCC.db database file, likely due to System Integrity Protection protecting the TCC database from direct access. The tool call itself reported success (status ok, exit_code 0), but the command output contained the database open error.

## Facts
- Terminal command queried sqlite3 TCC.db for accessibility service entries
- Database path: /Users/davec/Library/Application Support/com.apple.TCC/TCC.db
- Error: unable to open database file (likely SIP/System Integrity Protection restriction)
- Command exit code was 0 despite database open failure
- Task ID: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f

## Concepts
- macOS TCC (Transparency, Consent, and Control)
- SIP System Integrity Protection
- sqlite3 database access
- macOS accessibility permissions

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
